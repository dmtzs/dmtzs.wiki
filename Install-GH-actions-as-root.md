In this case if we want to install a self hosted runner as root we will need to do a few extra steps than the ones that appears in the usual steps provided by the same github. Let's start.
```
sudo su
```
And then you can start doing the commands:
```
mkdir actions-runner && cd actions-runner
```
Download the latest runner package (get URL from repo's New Runner section).
```
curl -o actions-runner-linux-x64-2.321.0.tar.gz -L https://github.com/actions/runner/releases/download/v2.321.0/actions-runner-linux-x64-2.321.0.tar.gz
```
Extract the installer:
```
tar xzf ./actions-runner-linux-x64-2.321.0.tar.gz
```
So in order to execute `config.sh` as root we need to add a env var before executing the final command, we need to execute the next one but get token and url from repo's new runner section
```
RUNNER_ALLOW_RUNASROOT="1" ./config.sh --url <repo_url> --token <token_from_github>
```
Then you can run the next command (should be like inactive):
```
RUNNER_ALLOW_RUNASROOT="1" ./svc.sh status
```
Then you can execute the next command :
```
RUNNER_ALLOW_RUNASROOT="1" ./svc.sh start
```
Then you can execute again the status command to verify now is running