# Jenkins Trigger Examples (GCP + DVC + GKE)

The same MLOps pipeline (checkout, install, `dvc pull`, build and push image, deploy to GKE) started in different ways.

## Quick start
1. Add Jenkins credentials: `github-token` (GitHub access) and `gcp-key` (Secret file, service-account JSON).
2. Agent needs Linux, Python 3 with venv, Docker, `gcloud`, `kubectl` and the GKE auth plugin.
3. Create a Pipeline job (Pipeline script from SCM), and set **Script Path** to the file you want. Copy that file into your repository first.
4. **Run the job once manually.** Jenkins only registers a `triggers {}` block after it has run.

## Trigger types

| Type | File | Starts when | Use when |
|---|---|---|---|
| Manual | any | You click **Build Now** | Testing |
| Webhook | `Jenkinsfile.webhook` | GitHub sends a push event | Jenkins is reachable from GitHub |
| Poll SCM | `Jenkinsfile.poll-scm` | A periodic check finds changes | Jenkins is behind a firewall |
| Cron | `Jenkinsfile.scheduled` | On a schedule | Nightly retraining or checks |
| Upstream | `Jenkinsfile.upstream` | Another job succeeds | The job follows a build job |
| Downstream | `Jenkinsfile.downstream-example` | Another pipeline calls it | The caller passes parameters |
| Remote/API | `Jenkinsfile.remote` | An HTTP request arrives | External tools start builds |

These are alternatives. Several on one deployment job can cause duplicate deployments.

### Webhook
Install the GitHub plugin. In GitHub go to **Settings > Webhooks > Add webhook**:
- Payload URL: `https://YOUR_JENKINS_URL/github-webhook/`
- Content type: `application/json`
- Event: just the push event

### Poll SCM and cron
| Expression | Meaning |
|---|---|
| `H/5 * * * *` | About every 5 minutes |
| `H * * * *` | About hourly |
| `H 0 * * *` | Daily, around midnight |
| `H 9 * * 1-5` | Weekdays, around 9 AM |
| `H 0 * * 0` | Sundays, around midnight |

`H` spreads jobs over time. Times use the Jenkins controller's timezone.

### Upstream
Set `upstreamProjects` to the exact job name (for folders, `team/mlops-build-job`).

### Downstream
Create `mlops-deploy-job`, then add this stage to the calling pipeline:
```groovy
stage('Trigger downstream job') {
    steps {
        build job: 'mlops-deploy-job',
              parameters: [string(name: 'IMAGE_TAG', value: 'latest')],
              wait: true, propagate: true
    }
}
```

### Remote/API
In the job, enable **Trigger builds remotely** and set a long random token. Call it with a Jenkins user's API token:
```bash
curl -X POST --user "$JENKINS_USER:$JENKINS_API_TOKEN" \
  "https://YOUR_JENKINS_URL/job/JOB_NAME/build?token=$TRIGGER_TOKEN"
```
Use HTTPS and never commit either token. For parameterized jobs use `buildWithParameters`.

## Before production
- These examples push an image and deploy. Start with a test cluster.
- With the tag `latest`, `kubectl apply` does not roll out a new image if `deployment.yaml` is unchanged. Use the commit SHA as the tag and set it in the manifest, or run `kubectl rollout restart deployment/<name>`.
- Consider a manual approval stage before deployment.

## Troubleshooting
- **Webhook silent:** check GitHub's delivery log and that Jenkins is reachable.
- **Cron or polling silent:** run the job once manually and check the syntax.
- **`dvc pull` fails:** check the `gcp-key` permissions on the storage bucket.
- **Docker push fails:** check Docker daemon access and registry permissions.
