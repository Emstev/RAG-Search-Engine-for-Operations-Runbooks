# 🔎 A RAG Search Engine for Operations Runbooks (Amazon Bedrock Knowledge Base)

> At 3 a.m. the on-call engineer has an alarm, an error code and no time to read twelve documents. Type the problem, get the **right runbook passages back, each with a score and the file it came from**. Source text only, never a made-up answer.

![AWS](https://img.shields.io/badge/AWS-Bedrock%20Knowledge%20Bases-FF9900?logo=amazonaws&logoColor=white)
![OpenSearch](https://img.shields.io/badge/Vector%20store-OpenSearch%20Serverless-005EB8)
![Embeddings](https://img.shields.io/badge/Embeddings-Titan%20Text%20V2-purple)
![Region](https://img.shields.io/badge/Region-eu--west--2-blue)
![Top 1](https://img.shields.io/badge/Right%20runbook%20first-13%2F14-brightgreen)
![Built with](https://img.shields.io/badge/Built%20with-Cloudboosta-purple)

![Architecture](architecture.png)

![Architecture](runbooksearch.png)

![Architecture](cloudshellevaluation.png)

![Architecture](runbooksearchpage.png)







## 📥 Get the code

```bash
git clone https://github.com/Emstev/RAG-Search-Engine-for-Operations-Runbooks.git
cd RAG-Search-Engine-for-Operations-Runbooks
```

---

## 📌 The problem

Harbourline Freight's operations team keeps its runbooks (step-by-step guides for fixing problems) in a shared folder. The team lead wants a search engine for them: **type the problem, get back the right passages**. Not a chatbot that writes its own answer, but the **source text itself**, so the engineer can trust it.

## 💡 The solution

| Piece | What it does |
|---|---|
| **12 runbooks and SOPs** | A script in CloudShell writes three copies, one per way of cutting them into pieces (chunking) |
| **Amazon S3 bucket** | Holds the three copies in `default/`, `hier/` and `none/`, each file with a small metadata file (team, service, year) |
| **Bedrock Knowledge Base `runbook-search-kb`** | Three data sources, each reading one folder and cutting the files differently |
| **Titan Text Embeddings V2** | Turns every piece of text into a **vector** (a list of numbers that captures its meaning) |
| **OpenSearch Serverless** | The vector store. It finds the closest vectors to a question and supports hybrid search |
| **`search.py` and `evaluate.py`** | Call the **Retrieve API** and measure how often the right runbook comes back |
| **Runbook Search page** | A web page where engineers type what is going wrong and see the best passages |

### Words worth knowing

| Term | Plain English |
|---|---|
| **RAG** | Retrieval-augmented generation. Here we use only the *retrieval* half: find the right text |
| **Chunking** | How documents are cut into pieces before they are searched |
| **Semantic search** | Finds text by *meaning* |
| **Hybrid search** | Meaning **plus** exact words, so error codes and internal names are not missed |
| **Metadata filter** | Narrow results by team, service or year |

---

## 🧰 Tech stack

| Layer | Service |
|---|---|
| Documents | Amazon S3 |
| Retrieval | Amazon Bedrock Knowledge Bases, Retrieve API |
| Embeddings | Amazon Titan Text Embeddings V2 |
| Vector store | Amazon OpenSearch Serverless |
| Scripts | Python in AWS CloudShell |
| Web page | Private S3 + CloudFront + API Gateway HTTP API + Lambda |

> ⚠️ **Cost warning:** the OpenSearch Serverless collection behind the Knowledge Base **bills every hour while it exists**. Do this in one sitting and finish with **Step 7: Clean up**.

---

## 📥 Get the code

```bash
git clone https://github.com/Emstev/RAG-Search-Engine-for-Operations-Runbooks.git
cd RAG-Search-Engine-for-Operations-Runbooks
```

---

## 🚀 Step-by-step setup

> **Prerequisites:** an AWS account in `eu-west-2` (London) with Bedrock access to **Titan Text Embeddings V2**, and AWS CloudShell.

### Step 1: Put the runbooks in Amazon S3

```bash
cd ~ && mkdir -p runbook-lab && cd runbook-lab
python3 make_corpus.py          # writes the 12 runbooks, 3 copies, plus metadata files
ls                              # bucket.txt  corpus  make_corpus.py  queries.json  search.py ...
```

`make_corpus.py` writes the runbooks into `corpus/default/`, `corpus/hier/` and `corpus/none/`. Then upload the three folders to a **new S3 bucket** (its name is saved in `bucket.txt`).

> ✅ **Checkpoint:** the bucket shows `default/`, `hier/` and `none/`, each with runbook files and `.metadata.json` files (for example `"year": 2026`).

### Step 2: Create the Knowledge Base

In Amazon Bedrock → **Knowledge Bases** → create `runbook-search-kb`:

| Setting | Value |
|---|---|
| Name | `runbook-search-kb` |
| Data source 1 | `runbooks-default` → `default/` folder, **default chunking** |
| Embeddings model | Titan Text Embeddings V2 |
| Vector store | Amazon OpenSearch Serverless (quick create) |

Then **Sync** the data source.

> ✅ **Checkpoint:** status **Available**, and the sync finishes without failures.

### Step 3: Add two more chunking methods and sync

| Data source | Folder | Chunking |
|---|---|---|
| `runbooks-default` | `default/` | Default |
| `runbooks-hierarchical` | `hier/` | Hierarchical (small pieces inside bigger parent pieces) |
| `runbooks-no-chunking` | `none/` | **None** (each file is one piece) |

> ✅ **Checkpoint:** the Knowledge Base shows **Data source (3)**, all **Available** and synced.

### Step 4: Search the runbooks from Python

```bash
python3 search.py "Customers see ERR-5031 on the tracking page" --k 3
```

Result (semantic search, default chunking):

| Rank | Score | File |
|---|---|---|
| 1 | 0.553 | `rb-api-5xx.md` ✅ |
| 2 | 0.421 | `sop-oncall-handover.md` |
| 3 | 0.419 | `sop-oncall-handover.md` |

**Options of `search.py`:**

| Option | What it does |
|---|---|
| `--strategy {default,hier,none}` | Pick which chunking copy to search |
| `--hybrid` | Meaning **plus** exact words |
| `--k K` | How many passages to return |
| `--team TEAM`, `--year YEAR` | Metadata filters |

**Three things to try:**

```bash
# 1. Bare internal names: meaning-only search struggles, hybrid helps
python3 search.py "freight-web" --k 3
python3 search.py "freight-web" --k 3 --hybrid

# 2. Two versions of one runbook (2024 and 2026): filter out the old one
python3 search.py "The depot VPN tunnel is down, what do I do?" --k 3
python3 search.py "The depot VPN tunnel is down, what do I do?" --k 3 --year 2026

# 3. Compare how much text each chunking returns for the same question
python3 search.py "How fast must a SEV1 page be acknowledged before it escalates?" --k 1 --strategy default
python3 search.py "How fast must a SEV1 page be acknowledged before it escalates?" --k 1 --strategy hier
python3 search.py "How fast must a SEV1 page be acknowledged before it escalates?" --k 1 --strategy none
```

> 💡 **What you will see:**
> - With `--year 2026`, only the **current** VPN runbook comes back, not the outdated 2024 one
> - For the SEV1 question, default chunking returns a **206-word** passage, while no chunking returns the whole **949-word** handbook

> ✅ **Checkpoint:** each command prints a ranked list with scores, file names and a short excerpt.

### Step 5: Measure the search and recommend a setup

One good result is not proof. `evaluate.py` runs **14 test questions** through all six setups (3 chunkings × 2 search types) and checks whether the right runbook comes back.

```bash
python3 evaluate.py
```

| Chunking | Search | Right runbook at top 1 | In top 3 | Wrong at top 1 |
|---|---|---|---|---|
| default | semantic | 12/14 | 13/14 | Q11, Q12 |
| **default** | **hybrid** | **13/14** | **14/14** | Q2 |
| hierarchical | semantic | 12/14 | 13/14 | Q11, Q12 |
| hierarchical | hybrid | 13/14 | 14/14 | Q2 |
| none | semantic | 12/14 | 13/14 | Q11, Q12 |
| none | hybrid | **14/14** | 14/14 | none |

The results are saved in `evaluation.json`. On the four questions that use bare internal names (Q11 to Q14), meaning-only search got **2 of 4** right and hybrid got **4 of 4**.

**Example test questions** (`queries.json`):

| # | Question |
|---|---|
| Q1 | Customers see ERR-5031 on the tracking page |
| Q2 | My function keeps hitting its time limit and the logs say Task timed out |
| Q3 | Container keeps stopping with exit code 137 |
| Q4 | Label print jobs are waiting too long in the queue |
| Q5 | 403 when downloading a file encrypted with our own KMS key |
| Q6 | How fast must a SEV1 page be acknowledged before it escalates? |
| Q7 | ProvisionedThroughputExceededException on the shipments table |
| Q8 | The certificate expires in 20 days and still says pending validation |
| Q9 | Why did our NAT gateway bill jump this week? |
| Q10 | The depot VPN tunnel is down, what do I do? |
| Q11, Q12 | Bare internal names `freight-web` and `freight-orders` |

### Recommendation for the platform team

**For a team that searches mostly by internal system names:**

1. **Use default chunking with hybrid search** for the on-call runbook search.
2. On 14 test questions it put the right runbook **first 13 times (13/14 at top 1)** and **in the first three every time (14/14 at top 3)**.
3. **Hybrid search is what makes the difference.** Semantic search alone scored 12/14 at top 1 because it missed the bare internal names `freight-web` and `freight-orders` (Q11, Q12).
4. It still gets **Q2 wrong at top 1** ("My function keeps hitting its time limit and the logs say Task timed out"), although the right runbook is in the top three.
5. **The trade-off:** hierarchical chunking with hybrid search scored the same as default (13/14, 14/14). **No chunking with hybrid search scored 14/14 at top 1, one better**, but it returns up to a whole runbook (for example 949 words instead of about 200), which is slow to read at 3 a.m. Default chunking returns a short passage. With only 14 questions, one extra correct answer is a small difference.
6. **Next step:** add five questions phrased the way engineers describe timeouts, run `evaluate.py` again, and keep this setup if Q2 moves to first place.

### Step 6: Give on-call engineers a Runbook Search page

| Piece | Setup |
|---|---|
| Page | `index.html` in a **private S3 bucket**, served by **CloudFront** over HTTPS |
| API | **API Gateway HTTP API** with default route throttling (burst 5, rate 2) |
| Function | **Lambda** that calls the Retrieve API |
| Protection | A passcode sent in the `x-passcode` header |

```bash
# let the HTTP API invoke the function, then throttle it
aws lambda add-permission --function-name <your-function> --statement-id allow-http-api \
  --action lambda:InvokeFunction --principal apigateway.amazonaws.com \
  --source-arn "arn:aws:execute-api:eu-west-2:$ACCOUNT_ID:$API_ID/*" --region eu-west-2

aws apigatewayv2 update-stage --api-id "$API_ID" --stage-name '$default' \
  --default-route-settings ThrottlingBurstLimit=5,ThrottlingRateLimit=2 --region eu-west-2

# wrong passcode must fail
curl -s -X POST "$API_URL" -H "content-type: application/json" -H "x-passcode: wrong-guess" \
  -d '{"question":"Customers see ERR-5031 on the tracking page"}'
# right passcode must work
curl -s -X POST "$API_URL" -H "content-type: application/json" -H "x-passcode: $PASSCODE" \
  -d '{"question":"Customers see ERR-5031 on the tracking page"}' | jq .
```

> ✅ **Checkpoint:**
> - Wrong passcode → `{"error": "Wrong passcode."}`
> - Right passcode → `"answer": "Found 5 passages in the default chunking copy, best match first."` plus `sources` with file name, score and excerpt
> - On the page, **Customers see ERR-5031 on the tracking page** shows **Tracking API returns 5XX errors (ERR-5031)** first, marked **BEST MATCH**, with its score and file `rb-api-5xx.md`
> - An off-topic question such as *"What is the best pizza topping?"* shows **No matching runbook**, not an invented answer

> 📌 The page has a **Chunking setup** switch (Default, Hierarchical, No chunking), so engineers and testers can see how each copy behaves.

> ⚠️ **Never commit your passcode.** Keep it in an environment variable (`$PASSCODE`), never in the repo or screenshots.

### Step 7: Clean up (important)

The OpenSearch Serverless collection bills by the hour. When you finish:

1. Delete the **Knowledge Base** (and choose to delete its vector store)
2. Delete the **OpenSearch Serverless collection** if it still exists
3. Delete the **S3 buckets**, the **CloudFront distribution**, the **API** and the **Lambda function**

---

## 🛡️ Design choices

| Choice | Why |
|---|---|
| Return source text, not a generated answer | The engineer can trust it |
| Show score and file name | Easy to judge and to open the original |
| "No matching runbook" for weak matches | Honest instead of confident and wrong |
| Metadata filters (team, year) | Avoid outdated runbooks |
| Passcode + throttling on the API | A public page can't be hammered |
| 14-question evaluation | Evidence, not one lucky result |

## 🗂️ Suggested repo structure

```
RAG-Search-Engine-for-Operations-Runbooks/
├── README.md
├── architecture.svg
├── make_corpus.py
├── search.py
├── evaluate.py
├── queries.json
├── evaluation.json
├── web/index.html          # Runbook Search page (no passcode inside)
├── lambda/                 # Retrieve API function
└── docs/screenshots/
```

## 🔮 Next steps

- Add five timeout-style questions and re-run `evaluate.py`
- Add a re-ranking step or a larger test set
- Track which questions engineers search for and add the missing runbooks
- Alert when a runbook has not been reviewed for a year

---

## 🎓 About

Built as part of the **Cloudboosta Academy** AI on AWS course.

**Emmanuel Ekwonu**: Cloud / DevOps / SRE engineer.

`#LearningWithCloudboosta` `#AmazonBedrock` `#RAG` `#OpenSearch` `#AWS`
