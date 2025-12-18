# Exporting File List from AWS

Joshua Ellis may request a list of files which were uploaded to the bucket. The simplest way to get this is to run a command via the AWS CLI in order to output this list. In this guide I've opted to use Docker since it requires very little setup.

### Access Credentials

In order to interact with the bucket you will need to mount some access credentials into the container when it starts up. This ensures that the bucket has access to the Joshua Ellis Credentials. To set this up before running this script you need to create a new `~/.aws/credentials` file on your local machine with the following content:

```
[default]
aws_access_key_id = <access-key-from-lastpass>
aws_secret_access_key = <secret-key-from-lastpass>
```

### Running the Docker Container to Get the File List

Once this has been added you can run the following command to pull the list into a text file on the current directory. This command spins up a new docker container, with the credentials shared within it and outputs the file list to a `.txt` file. This file can then be imported into a Google Sheet and handed over to the relevant person.

```
docker run --rm -it -v ~/.aws:/root/.aws amazon/aws-cli s3 ls s3://joshua-ellis-website-files --recursive | awk '{$1=$2=$3=""; print $0}' | sed 's/^[ \t]*//' > test.txt
```
