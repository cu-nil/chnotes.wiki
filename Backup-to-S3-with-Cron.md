These directions assume some knowledge of AWS and command line tools. I suggest a managed solution (like Dropbox or Jungle Disk) if these steps are too difficult for the reader.

1. In your AWS Console navigate to Identity and Access Management (IAM) console. Create a new user. Attach the Amazon S3 full access policy. Note Access Key ID and Secret Access Key.

2. Back in the AWS Console, navigate to S3. Create a bucket to store your backup. Give it a name. Select a reasonable region near you.

3. Navigate to the bucket. Enable versioning in the properties. In the "Lifecycle" tab create a rule to archive objects XX days after creation. This will help keep the costs down.

4. Back on your machine `pip install aws-cli` or [follow the directions from Amazon](http://docs.aws.amazon.com/cli/latest/userguide/installing.html) to install aws-cli.

5. In your home directory `mkdir .aws/` and `touch config`. Edit `config` to include:

```
[default]
aws_access_key_id=XXXXXXXXXXXXX
aws_secret_access_key=XXXXXXXXXXXXXXXXXXXXXXXXXXXX
```
6. Setup [auto completion of aws-cli](http://docs.aws.amazon.com/cli/latest/userguide/cli-command-completion.html).

7. Run the first backup manually: `aws s3 sync SOURCE s3://TARGET-BUCKET`

8. Set up `cron` to run daily or weekly. `crontab -e`
