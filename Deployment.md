## Docker

```
docker-compose up
```

Pre-built image at: https://hub.docker.com/repository/docker/vipul20/slack-standup

Make sure to update the following environment variables in [`docker-compose.yml`](./docker-compose.yml)

#### Slack tokens

- `SLACK_SIGNING_SECRET`: Slack signing secret
- `SLACK_API_TOKEN`: Bot user oauth token.

#### Other application environment variables

- `SQLALCHEMY_DATABASE_URI`: URI of the database to use. By default, a Sqlite DB is configured.

## Kubernetes

Deploy on an existing Kubernetes using the helm chart in the repository [here](https://github.com/vipul-sharma20/slate/tree/master/charts) like below.
 
```
helm install --name slack-standup . values.yaml
```

#### Configuring k8s crons

Apply crons as below
```
kubectl apply -f crons/crons.yaml
```

These are crons for reminding teams for standup submissions and publishing
submissions on a Slack channel. Please edit commands, cron trigger time etc. in
`crons.yaml` before applying.

## Manual

Check the [development doc](./development) if you want to manually setup the standup bot or looking for development. 
