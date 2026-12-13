# LG Support Agent: RAG on Agentforce with Amazon S3 and Data Cloud

An Agentforce service agent that answers customer questions from an FAQ PDF. The PDF lives in Amazon S3. When a file is added or changed, an AWS Lambda function notifies Salesforce Data Cloud, which extracts, chunks and indexes the document. A retriever grounds a prompt template, and the agent answers customers through Enhanced Chat on an Experience Cloud site.

## 🔗 Live demo

**[Open the LG Support site](https://orgfarm-8f46be4daf-dev-ed.develop.my.site.com/mahimaLGSupport)** and click the chat bubble in the bottom right corner.

Try asking:
- What is a MyLG account?
- What payment methods do you accept?
- Can I return a product if I change my mind?
- What is the warranty on LG washing machines? (not in the FAQ, so the agent says it couldn't find it)

## 🏗️ Architecture

```mermaid
flowchart LR
    A[FAQ PDF uploaded to S3 docs/] --> B[S3 event notification]
    B --> C[AWS Lambda]
    C -->|JWT Bearer OAuth| D[External Client App]
    C -->|file notification| E[Data Cloud unstructured DLO]
    E --> F[Unstructured DMO]
    F --> G[Search index: chunks + vectors]
    G --> H[Retriever]
    H --> I[Prompt template LG_Support]
    I --> J[Agentforce Service Agent]
    J --> K[Enhanced Chat on Experience Cloud site]
```

## 🧰 Tech stack

| Layer | Tools |
| --- | --- |
| Storage and events | Amazon S3, S3 event notifications |
| Integration | AWS Lambda, AWS Secrets Manager, IAM roles, AWS CLI |
| Authentication | OAuth 2.0 JWT Bearer flow, External Client App, x509 certificate |
| Data and search | Data Cloud: unstructured DLO and DMO, hybrid search index |
| AI | Retriever, Prompt Builder (Flex template), Agentforce Service Agent, Agent Script |
| Channel | Messaging for In-App and Web (Enhanced Chat), Embedded Service Deployment, Experience Cloud |
| Front end | Lightning Web Components |
| Tooling | Salesforce CLI, VS Code, Git |

## ⚙️ How it works

1. **Ingestion.** A PDF is uploaded to the S3 `docs/` folder. The S3 event notification triggers the Lambda.
2. **Authentication.** The Lambda signs a JWT with a private key stored in AWS Secrets Manager. Salesforce checks it against the certificate on the External Client App and returns an access token. No passwords are stored anywhere.
3. **File notification.** The Lambda tells Data Cloud which file changed. Data Cloud reads the file through the S3 connector into the unstructured data lake object and maps it to the data model object.
4. **Indexing.** The search index extracts the text, splits it into chunks (one per page here) and stores a vector for each chunk. Search type is hybrid: meaning plus keywords.
5. **Retrieval.** The retriever returns the chunks that best match the customer's question, ranked by score.
6. **Generation.** The `LG_Support` prompt template combines the question and the retrieved chunks, and tells the model to answer only from them. If nothing relevant is found, it returns a fixed fallback message instead of guessing.
7. **Conversation.** The agent's `LG FAQs` subagent calls the prompt template as an action. Customers reach the agent through the chat bubble on the Experience Cloud site.

## 📁 Repository structure

```
force-app/main/default/
├── aiAuthoringBundles/LG_Service_Agent_1/   Agent Script (router, subagents, LG_Support action)
├── genAiPromptTemplates/                    LG_Support prompt template
└── lwc/lgBanner/                            LWC that displays the site banner image
aws/
├── README.md                                Data pipeline setup: S3 to Lambda to Data Cloud
└── input_parameters_s3.example.conf         Installer config with explained placeholders
docs/screenshots/                            Screenshots used in the READMEs
```

## 🚀 Setup

The setup has two parts:

1. **Data pipeline (AWS and Data Cloud):** S3 bucket, IAM users, S3 connector, data lake and data model objects, search index, External Client App and the Lambda installer. See **[aws/README.md](aws/README.md)**.
2. **Salesforce AI setup:** retriever, prompt template, agent and Experience Cloud chat. See below.

<a id="salesforce-ai-setup"></a>

## 🤖 Salesforce AI setup

### Step 1: Create the retriever

The retriever is the piece that searches the PDF chunks and returns the best matches for a question.

1. In the Data Cloud app, open **AI Models** > **Retrievers** > **New**.
2. Choose **Individual Retriever**. It searches one search index.
3. Data source: **Data Cloud**. Pick the data space (`default`), the data model object (`LG_support_DMO`) and its search index.
4. Filters: none.
5. Configure results: set the number of results (for example `20`) and add these fields with **Add Field**, one at a time:

     | Field | Where to find it |
     | --- | --- |
     | Data Source | Direct attributes of `LG_support_DMO` |
     | Data Source Object | Direct attributes of `LG_support_DMO` |
     | Chunk | Related attributes > `LG_support_DMO chunk`. This is the text the AI reads |
     | Chunk Sequence Number | Related attributes > `LG_support_DMO chunk`. The chunk's position (page order) |

6. Citations are optional. Turn them on to let answers link back to the source page.
7. Save, then click **Activate**. Only active retrievers can be used by prompt templates and agents.
8. Click **Test** and ask a question. The best matching chunk should have the highest score.

<p align="center">
  <img src="docs/screenshots/retriever-details.png" alt="Retriever settings" width="800"><br>
  <em>Retriever settings: active, no filters, 4 returned fields, 20 results</em>
</p>

<p align="center">
  <img src="docs/screenshots/retriever.png" alt="Retriever test" width="800"><br>
  <em>Retriever test: for "What is a MyLG account?", the MyLG chunk ranks first (score 1.0)</em>
</p>

### Step 2: Create the prompt template

1. In **Setup** > **Prompt Builder**, create a **Flex** template named `LG Support`.
2. Open **Template Details** > **Resources** > **Configure Input** and add an input:
   - Type: **Free Text**
   - Name and API name: `QuestionText`
   - Require when template runs: ticked
3. Write the prompt, inserting resources with `@`:

   ```
   You are an intelligent assistant specialised in handling LG FAQs. Your task is to provide clear, concise and user friendly answers to user questions. Use only the most relevant content from the retrieved document to form your response.

   Summarise the response in simple, user friendly language, with clear formatting.

   User Query: {Input.QuestionText}

   Document: {Retrievers.LG_support_DMO Retriever}

   Your response should directly address the user's query using relevant details from the documents.
   Omit redundant or extraneous information.
   Provide actionable and easy to understand information.

   If no information is found, just return: I couldn't find specific information regarding {Input.QuestionText} in the system.
   ```
   The `{...}` parts are resources inserted with `@`, not typed text.

4. Select the retriever resource and set **Search Text** to `Input.QuestionText`, so the retriever searches with the customer's question. Set the number of results (for example `1` to send only the best chunk).
5. Save, preview with a test question, then **Activate**.

<p align="center">
  <img src="docs/screenshots/prompt-preview.png" alt="Prompt template preview" width="800"><br>
  <em>Prompt template preview: the question and retrieved chunk (Resolved Prompt) and the grounded answer (Generated Response)</em>
</p>

### Step 3: Create the agent user

The agent runs as its own user, separate from any admin.

1. Create a user with the **Einstein Agent** license and the **Einstein Agent User** profile. Untick "Generate new password", since nobody logs in as this user.
2. Assign these permission set licenses: **Agentforce Service Agent User**, **Einstein Prompt Templates** and **Data Cloud**.
3. Assign the permission set group **AgentforceServiceAgentUserPsg** and the permission set **Agentforce Service Agent Secure Base**.

### Step 4: Create the agent

1. In **Agentforce Builder**, create a Service Agent and select the agent user from Step 3.
2. Keep the router, Off Topic, Ambiguous Question and Escalation subagents. Remove template subagents that don't apply.
3. Add an **LG FAQs** subagent with instructions to call the `LG_Support` action for every customer question and never answer from general knowledge.
4. The action calls the prompt template. In Agent Script:

   ```
   LG_Support:
       description: "Answers customer questions using the LG FAQ document."
       target: "generatePromptResponse://LG_Support"
       inputs:
           "Input:QuestionText": string
               description: "The customer's question, in their own words."
               is_required: True
               is_user_input: True
       outputs:
           promptResponse: string
               description: "The answer generated from the LG FAQ document."
               is_used_by_planner: True
               is_displayable: True
   ```
   The full script is in [`force-app/main/default/aiAuthoringBundles`](force-app/main/default/aiAuthoringBundles). Keep the linked messaging variables (`EndUserId`, `RoutableId`, `ContactId`, `EndUserLanguage`, `ChannelType`); Agentforce needs them for chat channels.

5. Test in **Preview**, then click **Commit Version** and **Activate**.

To deploy the agent, prompt template and LWC from this repo instead:
```
sf org login web --alias my-org --set-default
sf project deploy start --source-dir force-app
```
Before deploying: create the `LGbanner` static resource (Step 6), and in the `.agent` file change `default_agent_user` to your own agent user's username (Step 3).

### Step 5: Add the agent to the Experience Cloud site

1. **Site:** create an Experience Cloud site, then in Experience Builder > Settings > General, tick **Public can access the site**, so visitors don't hit a login page.
2. **Messaging channel:** Setup > **Messaging Settings** > **New Channel** > **Messaging for In-App and Web**. Set the domain to your site's domain, Routing Type to **Agentforce Service Agent** with your agent, and a Messaging Session queue as the fallback.
3. **Deployment:** Setup > **Embedded Service Deployments**, open the deployment created with the channel, and **Publish** it.
4. **CORS:** Setup > **CORS** > add your site's domain.
5. **Chat bubble:** in Experience Builder, drag the **Embedded Messaging** component onto the page, select your deployment, and **Publish** the site.
6. Open the site in a private window and start a chat.

<p align="center">
  <img src="docs/screenshots/chat.png" alt="Agent answering on the Experience Cloud site" width="400"><br>
  <em>The LG Service Agent answering on the Experience Cloud site</em>
</p>

### Step 6: Banner LWC (optional)

`lgBanner` displays the site banner image from a static resource named `LGbanner`. The image is not included in this repo. Upload your own as a static resource named `LGbanner` with **Cache Control: Public** (so site visitors can see it), deploy the component, and drag **LG Banner** onto the page in Experience Builder.

## 🧪 Testing

| Test | Question | Result |
| --- | --- | --- |
| Retriever ranking | What payment methods does the LG online shop accept? | Payment chunk ranked first (score 1.0) |
| Retriever ranking | What is a MyLG account? | MyLG chunk ranked first (score 1.0) |
| Grounded answer | What is myLG? | Correct answer from page 1 of the PDF |
| Fallback | What is the warranty on LG washing machines? | Says it couldn't find the information and offers to escalate to a live agent, no made-up answer |
| Off topic | What's the weather in Mumbai? | Agent redirects to supported topics |
| End to end | Chat on the Experience Cloud site | LG Service Agent joins and answers |

<p align="center">
  <img src="docs/screenshots/chat-fallback.png" alt="Fallback answer" width="400"><br>
  <em>Fallback: the agent says it couldn't find the answer and offers a live agent instead of guessing</em>
</p>

## 🧩 Challenges and fixes

| Challenge | Fix |
| --- | --- |
| The OAuth username-password flow is blocked in new Salesforce orgs | Used the JWT Bearer flow with an External Client App and a certificate |
| The Lambda installer required `AWS_SESSION_TOKEN`, which permanent IAM keys don't have | Removed that one check and loaded keys from the AWS CLI with `aws configure export-credentials` |
| Installer failed with "unsupported principal" and "unable to validate destination configurations" | Identified IAM eventual consistency (a new role or permission takes seconds to propagate) and re-ran the script, which skips existing resources |
| A blank Lambda code folder produced an invalid S3 path | Set an explicit folder (`lambda-code`) for the zip |
| The Service Agent template came with 10 generic subagents for cases, orders and verification | Rewrote the Agent Script with only the needed subagents (from 1,134 to about 170 lines) |
| Agent creation failed with a misleading "user limit" error | The hand-created agent user was missing permission set licenses and the Agentforce Service Agent permission set group |
| The prompt template action showed warnings for missing parameters | Added the standard inputs (`citationMode`, `isPreviewOnly`, `outputLanguage`) and outputs (`citations`, `generationId`) |
| The site showed a login page to visitors | Enabled public access for the Experience Cloud site |
| Old conversations, including another agent's, reappeared in the chat | Enhanced Chat sessions are persistent per browser; ended the conversation or tested in a private window |

## ⚠️ Disclaimer

This is a demo project for learning and portfolio use. It is not affiliated with or endorsed by LG Electronics. The FAQ content is used only as sample data.

## 📚 Credits

This project was built by following the Udemy course *Build a Salesforce Agent to Chat with Unstructured PDF Data* by **Salesforce Troop**. The implementation was done independently and adapted to the current Salesforce and AWS releases, including the JWT Bearer authentication, the automated S3 file notification pipeline, the Agent Script build, the agent user setup and the Enhanced Chat deployment.