The purpose of this tutorial is to show example code that downloads and uploads files to an AWS S3 bucket using the connectors provided by route1.io.

## Table of Contents
- [Importing the connector](#import)
- [Connecting to S3 with credentials](#connect)
- [Uploading local file to S3](#upload)
- [Downloading remote file from S3](#download)
- [Full example](#example)

---

## Prerequisites
- route1io_connectors installed
- Credentials 
  - AWS Access Key ID
  - AWS Secret Access Key 
  - Default region

---

## Importing the connector <a name="import"></a>

All AWS connectors can be found in the [`route1io_connectors.aws`](https://github.com/route1io/route1io-python-connectors/blob/main/route1io_connectors/aws.py) module

```python
from route1io_connectors import aws
```

---

## Connecting to S3 with credentials <a name="connect"></a>

Before we can interact with S3 via Python we have to use our credentials to create a connection

```python3 
AWS_ACCESS_KEY_ID = "YOUR_AWS_ACCESS_KEY_ID"
AWS_SECRET_ACCESS_KEY = "YOUR_AWS_SECRET_ACCESS_KEY"
REGION_NAME = "YOUR_DEFAULT_AWS_REGION"
s3 = aws.connect_to_S3(
    aws_access_key_id=AWS_ACCESS_KEY_ID,
    aws_secret_access_key=AWS_SECRET_ACCESS_KEY,
    region_name=REGION_NAME
)
```

---

## Uploading local file to S3 <a name="upload"></a>

With our `s3` connection, we're now able to easily upload a local file to an S3 bucket.

Parameters:
- *s3*: Connection to S3 that we instantiated with `aws.connect_to_S3`
- *bucket*: Name of the bucket to upload to 
- *local_fpath*: Relative or absolute filepath to the file to be uploaded
- *key* (optional): Name of the file as it will be stored in the bucket

If a `key` is not provided the function will use the `local_fpath` filename by default.

```python3
aws.upload_to_S3(
    s3=s3,
    bucket="your.s3.bucket",
    local_fpath="tmp/local_file.csv",
    key="local_file.csv"
)
```

---

## Downloading remote file from S3 <a name="download"></a>

With our `s3` connection, we're also able to easily download a remote file from an S3 bucket to our local machine.

Parameters:
- *s3*: Connection to S3 that we instantiated with `aws.connect_to_S3`
- *bucket*: Name of the bucket to upload to 
- *key*: Name of the file as it will be stored in the bucket
- *local_fpath* (optional): Relative or absolute filepath to the file to be uploaded

If a `local_fpath` is not provided the function will save the file as `key` by default.

```python3
aws.download_from_S3(
    s3=s3,
    bucket="your.s3.bucket",
    key="local_file.csv"
    local_fpath="tmp/local_file.csv",
)
```

---

## Full example <a name="example"></a>

Below is a full sample usage for downloading a file from AWS that can easily be copied and pasted into your own source code as needed.

```python3
from route1io_connectors import aws

# Credentials 
# NOTE: Storing credentials in source isn't a secure idea in practice. It's recommended you store them in a more secure place.
AWS_ACCESS_KEY_ID = "YOUR_AWS_ACCESS_KEY_ID"
AWS_SECRET_ACCESS_KEY = "YOUR_AWS_SECRET_ACCESS_KEY"
REGION_NAME = "YOUR_DEFAULT_REGION_NAME"

# Connect to S3 
s3 = aws.connect_to_S3(
    aws_access_key_id=AWS_ACCESS_KEY_ID,
    aws_secret_access_key=AWS_SECRET_ACCESS_KEY,
    region_name=REGION_NAME
)

# Download remote file from S3 bucket to local machine
aws.download_from_S3(
    s3=s3,
    bucket="your.s3.bucket",
    key="local_file.csv"
    local_fpath="tmp/local_file.csv",
)
