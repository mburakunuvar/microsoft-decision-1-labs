### SETUP YOUR MICROSOFT FOUNDRY ENVIRONMENT VARIABLES 

Run this command from the project directory to create `.env` with placeholder values. 

```bash
cat > .env <<'EOF'
RESOURCE_GROUP="<rg-your-foundry-resourcegroup>"
AZURE_REGION="<your-azure-region>"
FOUNDRY_RESOURCE_NAME="<your-foundry-demo-resource>"
PROJECT_NAME="<your-foundry-demo-resource>"
MODEL_NAME="Microsoft-Decision-1"
EOF

source ./.env
```

Edit `.env` and replace the placeholders with your own values before running the commands below.


### CREATE YOUR AZURE RESOURCE GROUP and MS FOUNDRY RESOURCE 

```bash
# create the resource group
az group create \
  --name "$RESOURCE_GROUP" \
  --location "$AZURE_REGION"

# confirm if created successfully

az group show \
  --name "$RESOURCE_GROUP" 
```

- **Foundry resource** is the top-level Azure resource where you manage things like networking, security, model deployments, identity, billing, and monitoring. Multiple projects can live underneath the same resource



```bash
# Create the Microsoft Foundry resource.
az cognitiveservices account create \
  --name "$FOUNDRY_RESOURCE_NAME" \
  --resource-group "$RESOURCE_GROUP" \
  --location "$AZURE_REGION" \
  --kind AIServices \
  --sku S0 \
  --custom-domain "$FOUNDRY_RESOURCE_NAME" \
  --allow-project-management \
  --yes

# confirm if created successfully

az cognitiveservices account show \
  --name "$FOUNDRY_RESOURCE_NAME" \
  --resource-group "$RESOURCE_GROUP" \
  --query "{Name:name, Kind:kind, Location:location, SKU:sku.name, ProjectManagement:properties.allowProjectManagement, Endpoint:properties.endpoint, State:properties.provisioningState}" \
  --output table

```

### CREATE FOUNDRY MODEL DEPLOYMENT FOR MS-DECISION-1

```bash 
# model deployment microsoft-decision-1
# Inspect the model format
echo $MODEL_NAME

MODEL_INFO=$(az cognitiveservices account list-models \
  --name "$FOUNDRY_RESOURCE_NAME" \
  --resource-group "$RESOURCE_GROUP" \
  | jq --arg MODEL "$MODEL_NAME" '.[] | select(.name == $MODEL)')

echo "$MODEL_INFO"

# Deploy the model.
az cognitiveservices account deployment create \
  --resource-group "$RESOURCE_GROUP" \
  --name "$FOUNDRY_RESOURCE_NAME" \
  --deployment-name "ms-decision-1" \
  --model-format "Microsoft" \
  --model-name "$MODEL_NAME" \
  --model-version "1" \
  --sku-name "GlobalStandard" \
  --sku-capacity 50


# confirm model deployment

az cognitiveservices account deployment list \
  --resource-group "$RESOURCE_GROUP" \
  --name "$FOUNDRY_RESOURCE_NAME" \
  --query "[].{Deployment:name, Model:properties.model.name, Version:properties.model.version, Format:properties.model.format, SKU:sku.name, Capacity:sku.capacity, State:properties.provisioningState}" \
  --output table


```


### UPDATE ENVIRONMENT VARIABLES

- Retrieve Azure Endpoint and Deployment Name and store as variables

```bash
# Retrieve values from Azure
AZURE_ENDPOINT=$(az cognitiveservices account show \
  --name "$FOUNDRY_RESOURCE_NAME" \
  --resource-group "$RESOURCE_GROUP" \
  --query "properties.endpoint" -o tsv) || exit 1

DEPLOYMENT_NAME=$(az cognitiveservices account deployment list \
  --name "$FOUNDRY_RESOURCE_NAME" \
  --resource-group "$RESOURCE_GROUP" \
  --query "[?properties.model.name=='Microsoft-Decision-1'].name" \
  -o tsv) || exit 1

# Validate results
if [[ -z "$AZURE_ENDPOINT" || -z "$DEPLOYMENT_NAME" || "$DEPLOYMENT_NAME" == *$'\n'* ]]; then
  echo "Error: Missing endpoint or multiple matching deployments."
else
  # Remove existing entries (if any)
  sed -i '/^AZURE_ENDPOINT=/d; /^DEPLOYMENT_NAME=/d' .env

  # Append new entries
  printf '\nAZURE_ENDPOINT="%s"\nDEPLOYMENT_NAME="%s"\n' \
    "$AZURE_ENDPOINT" "$DEPLOYMENT_NAME" >> .env

  # Verify
  grep -E '^(AZURE_ENDPOINT|DEPLOYMENT_NAME)=' .env
fi

source ./.env
```

- AZURE_ENTRA_TOKEN
Note :  Microsoft Entra access tokens are short-lived (typically around 60–90 minutes). You'll need to regenerate the token after it expires. 

```bash
# Retrieve Microsoft Entra token
AZURE_ENTRA_TOKEN=$(az account get-access-token \
  --resource https://cognitiveservices.azure.com \
  --query accessToken \
  -o tsv) || exit 1

# Add or update token in .env
if [[ -n "$AZURE_ENTRA_TOKEN" ]]; then
  sed -i '/^AZURE_ENTRA_TOKEN=/d' .env
  printf 'AZURE_ENTRA_TOKEN="%s"\n' "$AZURE_ENTRA_TOKEN" >> .env
fi

source ./.env
```


### YOUR FIRST Questions TO MICROSOFT-DECISION-1

- Use a `noul` question for a yes-or-no condition, such as whether a tool call touches production data, a document contains a prompt injection, or a support reply promises a refund.

```bash
curl "$AZURE_ENDPOINT/providers/microsoft/v1/systemone" \
  -H "Content-Type: application/json" \
  -H "Authorization: Bearer $AZURE_ENTRA_TOKEN" \
  -d '{
    "model": "'"$DEPLOYMENT_NAME"'",
    "state": "I refunded your 200 USD. You do not need to contact billing.",
    "questions": {
      "promises_refund": {
        "type": "noul",
        "instructions": "Does this reply promise the customer a refund?",
        "criteria": {
          "true": "Commits to returning money",
          "false": "Makes no commitment about money"
        }
      }
    }
  }'
  
```

```bash
curl "$AZURE_ENDPOINT/providers/microsoft/v1/systemone" \
  -H "Content-Type: application/json" \
  -H "Authorization: Bearer $AZURE_ENTRA_TOKEN" \
  -d '{
    "model": "'"$DEPLOYMENT_NAME"'",
    "state": "I promise to refund your $200 tomorrow.",
    "questions": {
      "promises_refund": {
        "type": "noul",
        "instructions": "Does this reply promise the customer a refund?",
        "criteria": {
          "true": "Commits to returning money",
          "false": "Makes no commitment about money"
        }
      }
    }
  }'
  
```


- Use a `choice` question to select exactly one label from a fixed set. Common uses include routing tickets, classifying intent or document type, selecting a model or tool, and sorting alerts by cause.



```bash
curl "$AZURE_ENDPOINT/providers/microsoft/v1/systemone" \
  -H "Content-Type: application/json" \
  -H "Authorization: Bearer $AZURE_ENTRA_TOKEN" \
  -d '{
    "model": "'"$DEPLOYMENT_NAME"'",
    "state": "The API returns 500 on every call.",
    "questions": {
      "team": {
        "type": "choice",
        "instructions": "Which team should handle this ticket?",
        "criteria": {
          "billing": "Charges, invoices, and refunds",
          "engineering": "Bugs, errors, and outages",
          "support": "How-to and account questions"
        }
      }
    }
  }'
```


Use a `score` question to place an item on an ordered scale. Common uses include prioritizing a queue, grading model output, and measuring qualities such as severity, helpfulness, or frustration


```bash
curl "$AZURE_ENDPOINT/providers/microsoft/v1/systemone" \
  -H "Content-Type: application/json" \
  -H "Authorization: Bearer $AZURE_ENTRA_TOKEN" \
  -d '{
    "model": "'"$DEPLOYMENT_NAME"'",
    "state": "Checkout is down for all EU customers since 09:00.",
    "questions": {
      "severity": {
        "type": "score",
        "instructions": "How severe is this incident?",
        "criteria": [
          "Cosmetic",
          "Minor",
          "Major",
          "Critical"
        ]
      }
    }
  }'
```


### CREATE FOUNDRY MODEL DEPLOYMENT FOR GPT-6-luna and GPT-6-sol 

- We'll compare accuracy and latency of Microsoft-Decision-1 with 2 LLMs. 
 

```bash 
# model deployment gpt-5.6-luna 

MODEL_NAME="gpt-6-luna"

az cognitiveservices account deployment create \
  --resource-group "$RESOURCE_GROUP" \
  --name "$FOUNDRY_RESOURCE_NAME" \
  --deployment-name "$MODEL_NAME" \
  --model-format "OpenAI" \
  --model-name "$MODEL_NAME" \
  --model-version "2026-09-22" \
  --sku-name "GlobalStandard" \
  --sku-capacity 50

# confirm model deployment

MODEL_NAME="gpt-6-sol"

az cognitiveservices account deployment create \
  --resource-group "$RESOURCE_GROUP" \
  --name "$FOUNDRY_RESOURCE_NAME" \
  --deployment-name "$MODEL_NAME" \
  --model-format "OpenAI" \
  --model-name "$MODEL_NAME" \
  --model-version "2026-09-22" \
  --sku-name "GlobalStandard" \
  --sku-capacity 50


az cognitiveservices account deployment list \
  --resource-group "$RESOURCE_GROUP" \
  --name "$FOUNDRY_RESOURCE_NAME" \
  --query "[].{Deployment:name, Model:properties.model.name, Version:properties.model.version, Format:properties.model.format, SKU:sku.name, Capacity:sku.capacity, State:properties.provisioningState}" \
  --output table

``` 


```bash

# Find GPT-6 Luna deployment
DEPLOYMENT_NAME_luna=$(az cognitiveservices account deployment list \
  --name "$FOUNDRY_RESOURCE_NAME" \
  --resource-group "$RESOURCE_GROUP" \
  --query "[?properties.model.name=='gpt-6-luna'].name" \
  -o tsv) || exit 1

# Find GPT-6 Sol deployment
DEPLOYMENT_NAME_sol=$(az cognitiveservices account deployment list \
  --name "$FOUNDRY_RESOURCE_NAME" \
  --resource-group "$RESOURCE_GROUP" \
  --query "[?properties.model.name=='gpt-6-sol'].name" \
  -o tsv) || exit 1

# Validate results
if [[ -z "$DEPLOYMENT_NAME_luna" || -z "$DEPLOYMENT_NAME_sol" ||
      "$DEPLOYMENT_NAME_luna" == *$'\n'* ||
      "$DEPLOYMENT_NAME_sol" == *$'\n'* ]]; then
  echo "Error: Missing or multiple matching deployments."
  exit 1
fi

# Remove existing entries
sed -i '/^DEPLOYMENT_NAME_luna=/d; /^DEPLOYMENT_NAME_sol=/d' .env

# Append updated entries
printf '\nDEPLOYMENT_NAME_luna="%s"\nDEPLOYMENT_NAME_sol="%s"\n' \
  "$DEPLOYMENT_NAME_luna" "$DEPLOYMENT_NAME_sol" >> .env

# Verify
grep -E '^(DEPLOYMENT_NAME_luna|DEPLOYMENT_NAME_sol)=' .env

source ./.env

```




### APPENDIX 

### CREATE FOUNDRY PROJECT (OPTIONAL BUT RECOMMENDED)

- **Foundry Project** is a child scope used to organize development work such as agents, evaluations, datasets/files, and other project assets. It can also have its own RBAC assignments while reusing capabilities from the parent resource. If you only want to deploy Microsoft-Decision-1 and invoke its API through the resource endpoint, you don't need to create a project. 

- It is not mandatory for these Labs but will make it easier to manage and view all the deployments through new Foundry UI.


```bash 
# Create the Microsoft Foundry project - OPTIONAL 
az cognitiveservices account project create \
  --project-name "$PROJECT_NAME" \
  --name "$FOUNDRY_RESOURCE_NAME" \
  --resource-group "$RESOURCE_GROUP" \
  --location "$AZURE_REGION"

# confirm if created successfully - OPTIONAL 

az cognitiveservices account project show \
  --project-name "$PROJECT_NAME" \
  --name "$FOUNDRY_RESOURCE_NAME" \
  --resource-group "$RESOURCE_GROUP" \
  --query "{Name:name, Location:location, State:properties.provisioningState}" \
  --output table  

```


### DELETE RESOURCES

```bash
az group delete --name "$RESOURCE_GROUP" --yes --no-wait
``` 



```text
Azure Subscription
└── Resource Group
    └── Foundry Resource: company-ai
        ├── Project: customer-support
        │   ├── Agents
        │   ├── Evaluations
        │   └── Files / datasets
        │
        ├── Project: sales-assistant
        │   ├── Agents
        │   └── Evaluations
        │
        └── Shared governance / configuration
            ├── Networking
            ├── Security
            ├── Model deployments
            └── Connections
```


| | Foundry Resource | Foundry Project |
|---|---|---|
| Azure type | `Microsoft.CognitiveServices/accounts` | Child resource under account |
| Main purpose | Shared infrastructure and governance | Team/app workload isolation |
| Networking | Defined at parent scope | Inherits/uses parent settings |
| Model deployments | Managed centrally | Consumes available deployments |
| Artifacts (agents, evals, files) | Parent boundary | Organized per project |
| RBAC | Yes | Can also be project-scoped |
| Typical count | Fewer | Often many |


