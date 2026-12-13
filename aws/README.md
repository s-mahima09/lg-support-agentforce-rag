# ☁️ AWS file notification pipeline
 
Every time a file is added, changed or deleted in the S3 `docs/` folder, an AWS Lambda function tells Salesforce Data Cloud. This keeps the unstructured data lake object (UDLO) up to date without any manual refresh.
 
```
PDF uploaded to S3  →  S3 event  →  AWS Lambda  →  Salesforce Data Cloud
```
 
## 📑 Contents
 
- [Official references](#-official-references)
- [What the installer creates](#️-what-the-installer-creates-in-your-aws-account)
- [Two IAM users, two jobs](#-two-iam-users-two-jobs)
- [Part A: Before the installer](#part-a-before-the-installer)
- [Part B: Run the installer](#part-b-run-the-installer)
- [Part C: Test](#part-c-test)
- [Security](#-security)
- [Cost](#-cost)
 
---
 
## 📚 Official references
 
| Resource | Link |
| --- | --- |
| Salesforce guide: Create an Unstructured Data Connection from Amazon S3 | [developer.salesforce.com](https://developer.salesforce.com/docs/data/data-cloud-int/guide/c360-a-awss3-udlo.html) |
| Installer script and config template (`installers/aws`) | [forcedotcom/file-notifier-for-blob-store](https://github.com/forcedotcom/file-notifier-for-blob-store/tree/main/installers/aws) |
| Lambda function code (`aws_lambda_function.zip`) | [aws_lambda_function.zip](https://github.com/forcedotcom/file-notifier-for-blob-store/blob/main/cloud_function_zips/aws_lambda_function.zip) |
 
> [!NOTE]
> The installer script and the Lambda zip are Salesforce's open source code. They are not copied into this repo. Download them from the links above.
 
## 🏗️ What the installer creates in your AWS account
 
You only choose the names in the config file. The script creates these resources if they don't exist yet:
 
| Resource | Purpose |
| --- | --- |
| IAM role for the Lambda | The function's own permissions |
| Two Secrets Manager secrets | The External Client App consumer key and the RSA private key. Only the Lambda role can read them |
| S3 bucket for the Lambda code, plus a folder inside it | Holds `aws_lambda_function.zip` |
| Lambda function | Signs a JWT, gets a Salesforce access token, sends the file notification |
| Lambda resource permission | Lets the data bucket call the function |
| S3 event notification | Fires the Lambda for changes in the `docs` folder |
| CloudWatch logs | Lambda run logs, for debugging |
 
## 👥 Two IAM users, two jobs
 
| User | Example name | Permissions | Access key use case | Where its key lives |
| --- | --- | --- | --- | --- |
| #1 for Data Cloud | `DataCloudMahima` | S3 only | Third-party service | Inside the Salesforce S3 connector, permanently |
| #2 for the installer | `mahima-test-admin` | AdministratorAccess | Command Line Interface (CLI) | On your laptop, only during setup |
 
<p align="center">
  <img src="../docs/screenshots/iam-users.png" alt="IAM users and their permissions" width="800"><br>
  <em>The two IAM users and their permissions</em>
</p>
 
**Why two users?** User #1's key is stored inside Salesforce, so it should only be able to read S3. If it ever leaked, the damage stays limited to your files. User #2 needs admin rights to create roles, Lambda functions and secrets, so its key never leaves your laptop.
 
---
 
## Part A: Before the installer
 
### Step 1: Create the S3 bucket
 
Create a bucket for your PDFs, with a folder inside it (for example `docs`). Don't upload the PDF yet.
 
<p align="center">
  <img src="../docs/screenshots/s3-bucket.png" alt="S3 bucket with the docs folder" width="800"><br>
  <em>S3 bucket with the docs folder</em>
</p>
 
### Step 2: Create IAM user #1 for Data Cloud
 
Attach `AmazonS3FullAccess`, then create an access key with the use case **Third-party service**. Data Cloud uses this key to read your files.
 
> [!IMPORTANT]
> Save the Access Key ID and Secret Access Key right away, for example by downloading the .csv. AWS shows the secret only once, and you need both to create the S3 connector in Step 3. Never paste them into code, chat or a Git repo. If you lose the secret, create a new access key and delete the old one.
 
<details>
<summary><b>Optional: least privilege policy</b></summary>
 
`AmazonS3FullAccess` lets the user read, write and delete in every bucket in the account. It's fine for a demo. To limit the key to reading your one bucket, attach this custom policy instead:
 
```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Effect": "Allow",
      "Action": ["s3:ListBucket", "s3:GetBucketLocation"],
      "Resource": "arn:aws:s3:::your-data-bucket"
    },
    {
      "Effect": "Allow",
      "Action": "s3:GetObject",
      "Resource": "arn:aws:s3:::your-data-bucket/*"
    }
  ]
}
```
 
</details>
 
### Step 3: Create the Amazon S3 connector in Salesforce
 
1. In your Salesforce org, open **Data Cloud Setup** (gear icon > Data Cloud Setup).
2. In **Quick Find**, search for **Connectors** and select **Other Connectors**.
3. Click **New**, select **Amazon S3**, and click **Next**.
4. Fill in the connection:
 
| Field | Value |
| --- | --- |
| Connection name | Any name, for example `agentforcedemomahima` |
| Authentication | Access Key/Secret Based |
| AWS access key / secret access key | User #1's keys from Step 2 |
| Bucket name | Your data bucket from Step 1 |
| AWS region | The bucket's region, for example `us-east-2` |
| Parent directory | The folder from Step 1, with a trailing slash: `docs/` |
 
5. Click **Test Connection**, then **Save**. The status should show **Active**.
 
<p align="center">
  <img src="../docs/screenshots/s3-connector.png" alt="Amazon S3 connector in Data Cloud" width="800"><br>
  <em>Amazon S3 connector in Data Cloud: connection successful</em>
</p>
 
### Step 4: Create the data lake object, data model object and search index
 
1. In the Data Cloud app, go to **Data Lake Objects** > **New** > **From External Files** > **Amazon S3**, and choose your connector.
2. Set the directory to `/` (the connector's parent directory) and the file pattern to `*.pdf`.
3. Name the data lake object and its data model object. Keep **Enable semantic search with system defaults** ticked, and leave Knowledge Harmonization unticked.
 
Saving builds the whole set for you:
 
| Object | Type | What it holds | Analogy |
| --- | --- | --- | --- |
| `LG_support_DLO` | Unstructured data lake object (Directory Table) | The file details from S3 (path, size, ETag) | The loading dock |
| `LG_support_DMO` | Unstructured data model object | One tidy record per PDF | The store shelf |
| Search index `LG_support_DMO` | Search index configuration | The rules for cutting and searching the PDF (hybrid search) | The catalog system |
| `LG_support_DMO transcribe` | Created by the search index (Content) | The full text pulled out of the PDF | The product described in words |
| `LG_support_DMO chunk` | Created by the search index (Content) | The text cut into small pieces (one per page here) | The catalog pages |
| `LG_support_DMO index` | Created by the search index (Vector Embedding) | Each chunk's meaning as numbers, for meaning-based search | The index at the back of the catalog |
 
<p align="center">
  <img src="../docs/screenshots/udlo.png" alt="Unstructured data lake object settings" width="800"><br>
  <em>Unstructured data lake object settings</em>
</p>
 
> [!NOTE]
> The data model object stays empty for now. Files only appear after the Lambda is installed and a PDF is uploaded (Part C). Newer orgs also create a default retriever for the search index. Retrievers are covered in the [main README](../README.md#salesforce-ai-setup).
 
### Step 5: Create a key pair and certificate
 
The Lambda uses these to log in to Salesforce without a password (JWT Bearer flow). It signs its login message with the private key, and Salesforce checks the signature with the certificate.
 
**1. Make a project folder** so all the files stay together:
 
```bash
mkdir ~/lg-s3-notification && cd ~/lg-s3-notification
```
 
**2. Create the private key** (a 2048-bit RSA key):
 
```bash
openssl genrsa -out keypair.pem 2048
```
 
**3. Create the certificate** from that key, valid for 365 days:
 
```bash
openssl req -new -x509 -nodes -sha256 -days 365 -key keypair.pem -out certificate.crt
```
 
OpenSSL then asks a few questions. The answers are just labels on the certificate, and Salesforce doesn't check them:
 
| Prompt | Example |
| --- | --- |
| Country Name (2 letter code) | `US` |
| State or Province Name | `Maryland` |
| Locality Name (city) | `College Park` |
| Organization Name | Your name or project |
| Organizational Unit Name | Press Enter |
| Common Name | A name to recognize the certificate, for example `s3-sfdx-connection` |
| Email Address | Press Enter, or your email |
 
**4. Save the private key in PKCS8 format**, which the installer expects:
 
```bash
openssl pkcs8 -topk8 -nocrypt -in keypair.pem -out private.key
```
 
**5. Check the files:**
 
```bash
ls
```
 
You should see three files:
 
| File | What it is | Where it goes |
| --- | --- | --- |
| `keypair.pem` | The private key. The Lambda signs its login message with it | Stays on your laptop. The installer reads it (`PEM_FILE_PATH`) and stores it in AWS Secrets Manager |
| `private.key` | The same private key in PKCS8 format | Stays on your laptop |
| `certificate.crt` | The public certificate. Salesforce uses it to check the signature | Uploaded to the External Client App (Step 6) |
 
> [!TIP]
> The certificate can only check signatures, not create them, so it's safe to upload to Salesforce. Use the same set of files everywhere: if you create a new key, upload its new certificate too. The certificate expires after 365 days. When it does, create a new set and upload the new certificate.
 
### Step 6: Create the External Client App in Salesforce
 
1. In **Setup**, search for **External Client App Manager** and click **New External Client App**.
2. Enter a name, API name and contact email.
3. Expand **API (Enable OAuth Settings)** and select **Enable OAuth**.
4. **Callback URL:** `https://localhost/callback`. It's a required placeholder. The JWT Bearer flow never uses it.
5. **OAuth scopes:**
   - Manage user data via APIs (`api`)
   - Perform requests at any time (`refresh_token, offline_access`)
   - Manage Data Cloud Ingestion API data (`cdp_ingest_api`)
6. Under **Flow Enablement**, select **Enable JWT Bearer Flow** and upload `certificate.crt` from Step 5.
7. Save. Then open the **Policies** tab, click **Edit**, and set:
 
| Setting | Value |
| --- | --- |
| Permitted Users | Admin approved users are pre-authorized (click OK on the warning) |
| App Policies | Add the profile of the user the Lambda logs in as (for example System Administrator) |
| IP Relaxation | Relax IP restrictions |
 
8. Save. On the **Settings** tab, open **OAuth Settings** > **Consumer Key and Secret** and copy the **Consumer Key**. You need it for the installer config. The Consumer Secret is not used.
 
### Step 7: Create IAM user #2 for the installer
 
Attach `AdministratorAccess` and create an access key with the use case **Command Line Interface (CLI)**. Save both keys. You enter them with `aws configure` in Part B.
 
---
 
## Part B: Run the installer
 
### Step 1: Install the AWS CLI and jq, then sign in as user #2
 
```bash
aws --version
jq --version
aws configure
aws sts get-caller-identity
```
 
`aws configure` asks for user #2's Access Key ID, Secret Access Key, region (for example `us-east-2`) and output format (use lowercase `json`). The last command shows which user you're signed in as. The ARN should end with user #2's name. Newer Macs already include jq.
 
### Step 2: Download the installer files
 
Download these from the links at the top into your `lg-s3-notification` folder:
 
| File | What it is |
| --- | --- |
| `setup_s3_file_notification.sh` | The installer script |
| `input_parameters_s3.conf` | The settings file you fill in |
| `aws_lambda_function.zip` | The Lambda code. Keep it zipped; the script uploads it as is |
 
### Step 3: Fill in the config
 
Open `input_parameters_s3.conf` and replace every placeholder. Use [input_parameters_s3.example.conf](input_parameters_s3.example.conf) in this folder as a guide; every value is explained there. No quotes, no spaces.
 
To check your values without showing the Consumer Key:
 
```bash
grep -v '^#' input_parameters_s3.conf | grep -v '^$' | grep -v CONSUMER_KEY_VALUE
```
 
### Step 4: Load your AWS keys into the shell
 
The script checks for `AWS_SESSION_TOKEN`, which only temporary credentials have. With permanent IAM keys, remove that one check and load the keys saved by `aws configure`:
 
```bash
sed -i.bak 's/ || \[ -z "\$AWS_SESSION_TOKEN" \]//' setup_s3_file_notification.sh
eval "$(aws configure export-credentials --format env)"
echo $AWS_ACCESS_KEY_ID | cut -c1-4
```
 
The last command should print `AKIA`. The `.bak` file keeps the original script. Run the `eval` line again in any new Terminal window.
 
### Step 5: Run the installer
 
```bash
chmod +x setup_s3_file_notification.sh
./setup_s3_file_notification.sh input_parameters_s3.conf
```
 
`chmod +x` makes the script runnable. Answer `yes` to the four checklist questions. The script then runs 16 steps. Success ends with:
 
```
Step 16/16 : Event notification configuration on <bucket> bucket is Successful
```
 
> [!TIP]
> If a step fails with "unsupported principal" or "unable to validate destination configurations", wait a minute and run the script again. AWS takes a few seconds to recognize a new role or permission, and the script skips anything that already exists.
 
<p align="center">
  <img src="../docs/screenshots/installer.png" alt="Installer success output" width="800"><br>
  <em>Installer output: all 16 steps successful</em>
</p>
 
---
 
## Part C: Test
 
1. Upload your PDF to the `docs` folder in the S3 bucket. If it was already there, upload it again. The Lambda only reacts to uploads that happen after it exists.
2. Wait 2 to 5 minutes.
3. In Data Cloud, open the data model object and click **Preview**. You should see one row per PDF, with its file path and ETag.
 
<p align="center">
  <img src="../docs/screenshots/dmo-preview.png" alt="DMO preview showing the ingested PDF" width="800"><br>
  <em>The ingested PDF in the data model object preview</em>
</p>
 
4. Open **Data Explorer**, pick the chunk object, and check that the PDF was split into chunks.
 
<p align="center">
  <img src="../docs/screenshots/chunks.png" alt="PDF chunks in Data Explorer" width="800"><br>
  <em>The PDF split into 3 chunks in Data Explorer</em>
</p>
 
---
 
## 🔒 Security
 
| Do this | Why |
| --- | --- |
| Deactivate IAM user #2's access key after setup (IAM > Users > Security credentials > Actions > Deactivate) | The installer only needs admin access once. The pipeline keeps working because the Lambda uses its own role. |
| Never commit `keypair.pem`, `private.key`, `certificate.crt`, your real `input_parameters_s3.conf`, or AWS access key files | They let anyone log in to your Salesforce org or AWS account. They are already listed in `.gitignore`. |
 
## 💰 Cost
 
| Service | Cost |
| --- | --- |
| Secrets Manager | About $0.40 per secret per month (2 secrets, so about $0.80) |
| Lambda and S3 | Free tier, or a few cents for a small project |
 
---
 
**➡️ Next:** set up the retriever, prompt template and agent in the [main README](../README.md#salesforce-ai-setup).
 