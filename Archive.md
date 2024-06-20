The archive_files function is designed to handle the archiving of audio files (WAV and M4A formats) and their corresponding JSON metadata to various storage backends. This function supports archiving to Google Cloud Storage, AWS S3, SCP, and local file systems.

## Notes
* If you are using iCAD Alerting API or iCAD Player, Archiving needs to be enabled. The archived files will need to be accessible via URL wherever they are archived so those applications can access them.

## Archive Configuration Details

The archive configuration section is located in each system block. It specifies how and where files should be archived. This configuration includes enabling the archive process, selecting the archive type, setting paths, defining file extensions, and providing credentials for different storage backends.

### Configuration Block
This block would be located inside a system block for a specific system. 

```
"archive": {
    "enabled": 0,
    "archive_type": "scp",
    "archive_path": "",
    "archive_days": 0,
    "archive_extensions": [
      ".wav",
      ".m4a",
      ".json"
    ],
    "google_cloud": {
      "project_id": "",
      "bucket_name": "",
      "credentials_file": ""
    },
    "aws_s3": {
      "access_key_id": "",
      "secret_access_key": "",
      "bucket_name": "",
      "region": ""
    },
    "scp": {
      "host": "",
      "port": 22,
      "user": "",
      "password": "",
      "private_key_path": "",
      "base_url": "https://example.com/audio"
    },
    "local": {
      "base_url": "https://example.com/audio"
    }
}
```

### General Settings

- **enabled**: 
  - *Type*: `int`
  - *Description*: Indicates whether archiving is enabled.
    - `0`: Disable archiving.
    - `1`: Enable archiving.

- **archive_type**: 
  - *Type*: `str`
  - *Description*: Specifies the storage backend to use for archiving.
    - Possible values: `"google_cloud"`, `"aws_s3"`, `"scp"`, `"local"`.

- **archive_path**: 
  - *Type*: `str`
  - *Description*: The base path where the archived files will be stored.
    - For `"google_cloud"` and `"aws_s3"`, this is the path created in the bucket.
    - For `"scp"` and `"local"`, this is the full path to where the files should be copied.

- **archive_days**: 
  - *Type*: `int`
  - *Description*: The number of days after which archived files should be deleted.
    - `0`: No files will be deleted based on age.

- **archive_extensions**: 
  - *Type*: `list`
  - *Description*: A list of file extensions to be archived.
    - Example: `[".wav", ".m4a", ".json"]`.

### Google Cloud Storage Configuration

Use this to archive to a Google Cloud Storage Bucket.

- **google_cloud**: 
  - **project_id**: 
    - *Type*: `str`
    - *Description*: The Google Cloud project ID.
  - **bucket_name**: 
    - *Type*: `str`
    - *Description*: The name of the Google Cloud Storage bucket.
  - **credentials_file**: 
    - *Type*: `str`
    - *Description*: Path to the JSON file containing Google Cloud service account credentials.

### AWS S3 Configuration

Use this to archive to an AWS S3 Bucket.

- **aws_s3**: 
  - **access_key_id**: 
    - *Type*: `str`
    - *Description*: AWS access key ID.
  - **secret_access_key**: 
    - *Type*: `str`
    - *Description*: AWS secret access key.
  - **bucket_name**: 
    - *Type*: `str`
    - *Description*: The name of the AWS S3 bucket.
  - **region**: 
    - *Type*: `str`
    - *Description*: The AWS region where the S3 bucket is located.

### SCP (Secure Copy Protocol) Configuration

Use this to upload to a remote web server.

- **scp**: 
  - **host**: 
    - *Type*: `str`
    - *Description*: The hostname or IP address of the SCP server.
  - **port**: 
    - *Type*: `int`
    - *Default*: `22`
    - *Description*: The port number for SCP connection.
  - **user**: 
    - *Type*: `str`
    - *Description*: The username for SCP login.
  - **password**: 
    - *Type*: `str`
    - *Description*: The password for SCP login.
  - **private_key_path**: 
    - *Type*: `str`
    - *Description*: Path to the private key file for SCP authentication.
  - **base_url**: 
    - *Type*: `str`
    - *Description*: The base URL for accessing archived files.
    - Example: If archiving to a folder named `audio` on a web server whose root folder is `/var/www/public_html`, this would be `https://example.com/audio/`.

### Local Storage Configuration

Use this if there is a local web server on the machine.

- **local**: 
  - **base_url**: 
    - *Type*: `str`
    - *Description*: The base URL for accessing archived files.
    - Example: If archiving to a folder named `audio` on a web server whose root folder is `/var/www/public_html`, this would be `https://example.com/audio/`.