# gitops — k3s 배포 매니페스트 (Argo CD)

Argo CD가 이 저장소 `main` 브랜치를 기준으로 k3s를 동기화한다 (auto-sync, `prune`, `selfHeal`).
이미지 태그는 [apps](https://github.com/KT-Coconut-Cloud/apps) 저장소의 Jenkins가 수정하고, 사람은 매니페스트 변경만 PR로 올린다.

```
apps main 병합 ─▶ Jenkins ─▶ GHCR push (커밋 SHA 7자리)
                    └▶ 이 저장소 kustomization.yaml newTag 커밋 (jenkins-bot)
                          ─▶ Argo CD 동기화 ─┬▶ app      : result-app Deployment
                                              ├▶ pii-job  : WorkflowTemplate pii-pipeline
                                              └▶ argo     : Argo Workflows (Helm)
```

## 구성

| 폴더 | 내용 | 네임스페이스 |
| --- | --- | --- |
| `argocd/` | AppProject `coconut`, Application 3개 | argocd |
| `argo/` | Argo Workflows Helm values (차트 2.0.18) | argo |
| `pii-job/` | WorkflowTemplate, ServiceAccount, Role, NetworkPolicy | pii-job |
| `apps/result-app/` | 서비스 앱 Deployment, Service, Ingress, NetworkPolicy | app |
| `database/` | `primary-db`, `replica-db` Service와 수동 Endpoints, phpMyAdmin | database |

`database/`는 Argo CD Application이 없어 동기화 대상이 아니다.

## Argo CD

| Application | 소스 | 대상 |
| --- | --- | --- |
| `result-app` | `apps/result-app` (Kustomize) | app |
| `pii-job` | `pii-job` (Kustomize) | pii-job |
| `argo-workflows` | argo-helm 차트 + `$values/argo/values.yaml` | argo |

- AppProject `coconut`: 소스는 이 저장소와 argo-helm만, 대상은 app, pii-job, argo만 허용
- 클러스터 범위 리소스는 Argo Workflows 차트에 필요한 Namespace, CRD, ClusterRole, ClusterRoleBinding만 허용
- argo-workflows는 CRD 크기 때문에 `ServerSideApply=true`
- Argo Workflows 컨트롤러는 pii-job 네임스페이스의 워크플로만 실행, 서버 인증은 `client` 모드

## pii-job (가명처리 파이프라인)

`pseudonymize` → `review` → `export-gate` 순서로 실행하고, 성공이 아니면 `onExit`에서 `report-failure`를 실행한다.

| 설정 | 값 |
| --- | --- |
| 파라미터 | `run-id` (예: `20261201-01`) |
| 작업 볼륨 | PVC 1Gi, 워크플로 종료 시 삭제 |
| 제한 시간 | `activeDeadlineSeconds: 1800` |
| 파드 정리 | 성공 시 120초 뒤 삭제 (Alloy 로그 수집 시간 확보), 워크플로는 24시간 뒤 삭제 |
| 실행 계정 | SA `pii-pipeline`, `workflowtaskresults` create, patch만 허용 |
| 보안 컨텍스트 | 비루트(10001), `readOnlyRootFilesystem`, capabilities 전부 제거, seccomp `RuntimeDefault` |

```bash
argo submit -n pii-job --from workflowtemplate/pii-pipeline -p run-id=20261201-01
```

이미지 태그는 `pii-job/kustomizeconfig.yaml`에서 WorkflowTemplate 경로(`spec/templates[]/container/image`)를 지정해 Kustomize가 바꾸도록 했다.

## NetworkPolicy

| 대상 | 허용 (나가는 방향) | 들어오는 방향 |
| --- | --- | --- |
| pii-job | DNS, 원본 DB 3306, Vault 8200, API 서버 6443, 외부 443, `10.20.0.0/16` 443 (Tailscale → 중계 EC2 → S3 VPC 엔드포인트) | 전부 차단 |
| result-app | DNS, 외부 443 (S3, Lambda). 사설 대역 차단 | 8000만 허용 |

result-app은 사설 대역으로 나가지 못하므로 원본 DB와 클러스터 내부 서비스에 접근할 수 없다.

## 클러스터에 미리 만들어야 하는 값

Secret 값은 저장소에 두지 않는다.

| 네임스페이스 | 이름 | 종류 | 용도 |
| --- | --- | --- | --- |
| app | `result-app` | Secret | `session-secret`, `aws-access-key-id`, `aws-secret-access-key`, `accounts.json` |
| app, pii-job | `ghcr-pull` | Secret (docker-registry) | GHCR 이미지 pull |
| pii-job | `pii-pipeline-db` | Secret | 원본 DB 접속 정보 |
| pii-job | `pii-pipeline-aws` | Secret | 반출용 AWS 키, `LANDING_BUCKET`, `S3_ENDPOINT_URL` |
| pii-job | `vault-ca` | ConfigMap | Vault CA 인증서 (보안 담당 관리) |

Vault는 가명처리 단계의 HMAC 토큰화(Transit)에만 사용한다.

## 서비스 앱 접속

- Ingress: Traefik `web` 엔트리포인트, 호스트 `result.localtest.me`
- 호스트 없는 규칙도 있어 `http://localhost:8081` 포워딩으로도 접속됨
- Service에 `traefik.ingress.kubernetes.io/service.nativelb: "true"`: 이 클러스터에서 Traefik 파드가 파드 IP로 직접 붙지 못해 ClusterIP로 전달

## CI (Jenkins)

PR과 `main` 변경 시 실행한다. 실패는 모든 브랜치, 성공은 `main`만 Discord 알림.

| 단계 | 도구 | 내용 |
| --- | --- | --- |
| Secret scan | Gitleaks v8.28.0 | 커밋 이력 전체에서 키, 토큰 탐지 |
| Validate manifests | Kustomize v5.7.1, kubeconform v0.7.0 | `kustomize build` 결과와 `argocd/`, `database/`를 스키마로 검사 (`-strict`). CRD 스키마는 datreeio/CRDs-catalog |

## 작업 규칙

- `newTag`는 Jenkins가 수정하므로 직접 바꾸지 않음
- 매니페스트 추가, 변경은 PR과 승인 1명 필요
- 새 네임스페이스에 배포하려면 `argocd/project.yaml`의 `destinations`에 먼저 추가
