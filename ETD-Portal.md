## Dependencies

- [brew.sh](http://brew.sh) ([https://brew.sh](https://brew.sh/))
- Docker ([https://www.docker.com](https://www.docker.com/))
- awscli ([https://docs.aws.amazon.com/cli/latest/userguide/cli-chap-welcome.html](https://docs.aws.amazon.com/cli/latest/userguide/cli-chap-welcome.html))

### AWS cli

```bash
$ brew install awscli
$ aws configure --profile localstack
```

Use the following credentials

```bash
AWS_ACCESS_KEY_ID=test
AWS_SECRET_ACCESS_KEY=test
DEFAULT_REGION=eu-west-2
```

## Code

```bash
$ git clone git@github.com:UKForeignOffice/fco-etd-portal.git
$ cd fco-etd-portal
$ cp config/default.js.template config/default.js
$ ./run.sh
```