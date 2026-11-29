
### Prerequisites 

- An Azure subscription with a valid payment method. If you don't have an Azure subscription
- Access to Microsoft Foundry.
- Permission to create and manage model deployments. The Cognitive Services Contributor role lets you deploy models. For more information, see [Azure RBAC roles for AI + machine learning](https://learn.microsoft.com/en-us/azure/role-based-access-control/built-in-roles#ai--machine-learning) 
- An authentication method: Microsoft Entra ID (recommended) or an API key


### SETUP YOUR MICROSOFT FOUNDRY ENVIRONMENT VARIABLES 

Run these commands in Bash (for example, Azure Cloud Shell in Bash mode or Git Bash on Windows), from the project directory.
First, create `.env` with placeholder values:

```bash
cat > .env <<'EOF'
RESOURCE_GROUP="<rg-your-foundry-resourcegroup>"
AZURE_REGION="<your-azure-region>"
FOUNDRY_RESOURCE_NAME="<your-foundry-demo-resource>"
PROJECT_NAME="<your-foundry-demo-resource>"
# Default is Microsoft-Decision-1.1. Change to Microsoft-Decision-1 to use the original model.
MODEL_NAME="Microsoft-Decision-1.1"
EOF
```

Edit `.env` and replace the placeholders with your own values. Then load the settings:

```bash
source ./.env
```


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

## CREATE FOUNDRY MODEL DEPLOYMENT FOR MICROSOFT DECISION 1.1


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


# # model deployment microsoft-decision-1
# # Inspect the model format
# echo $MODEL_NAME

# MODEL_INFO=$(az cognitiveservices account list-models \
#   --name "$FOUNDRY_RESOURCE_NAME" \
#   --resource-group "$RESOURCE_GROUP" \
#   | jq --arg MODEL "$MODEL_NAME" '.[] | select(.name == $MODEL)')

# echo "$MODEL_INFO"

# # Deploy the model.
# az cognitiveservices account deployment create \
#   --resource-group "$RESOURCE_GROUP" \
#   --name "$FOUNDRY_RESOURCE_NAME" \
#   --deployment-name "ms-decision-1" \
#   --model-format "Microsoft" \
#   --model-name "$MODEL_NAME" \
#   --model-version "1" \
#   --sku-name "GlobalStandard" \
#   --sku-capacity 50


# # confirm model deployment

# az cognitiveservices account deployment list \
#   --resource-group "$RESOURCE_GROUP" \
#   --name "$FOUNDRY_RESOURCE_NAME" \
#   --query "[].{Deployment:name, Model:properties.model.name, Version:properties.model.version, Format:properties.model.format, SKU:sku.name, Capacity:sku.capacity, State:properties.provisioningState}" \
#   --output table

# UPDATE ENVIRONMENT VARIABLES

```


### UPDATE ENVIRONMENT VARIABLES

- Retrieve Azure Endpoint and Deployment Name and store as variables


```bash
# Load existing environment variables
source ./.env

# Retrieve Azure endpoint and validate deployment
if AZURE_ENDPOINT=$(az cognitiveservices account show \
  --name "$FOUNDRY_RESOURCE_NAME" \
  --resource-group "$RESOURCE_GROUP" \
  --query "properties.endpoint" -o tsv) &&
  [[ -n "$AZURE_ENDPOINT" ]] &&
  az cognitiveservices account deployment show \
    --name "$FOUNDRY_RESOURCE_NAME" \
    --resource-group "$RESOURCE_GROUP" \
    --deployment-name "$DEPLOYMENT_NAME" \
    --query "name" -o tsv >/dev/null; then

  # Update endpoint in .env
  sed -i '/^AZURE_ENDPOINT=/d' .env &&
  printf '\nAZURE_ENDPOINT="%s"\n' "$AZURE_ENDPOINT" >> .env &&
  source ./.env &&
  grep -E '^(MODEL_NAME|AZURE_ENDPOINT|DEPLOYMENT_NAME)=' .env

else
  echo "Error: Failed to retrieve endpoint or validate deployment."
fi

```

- AZURE_ENTRA_TOKEN
Note :  Microsoft Entra access tokens are short-lived (typically around 60–90 minutes). You'll need to regenerate the token after it expires. 

```bash
(
  AZURE_ENTRA_TOKEN=$(az account get-access-token \
    --resource https://cognitiveservices.azure.com \
    --query accessToken \
    -o tsv) || exit 1

  if [[ -z "$AZURE_ENTRA_TOKEN" ]]; then
    echo "Error: Azure CLI returned no token. Check your Azure CLI sign-in." >&2
    exit 1
  fi

  # Save the token without printing it.
  sed -i '/^AZURE_ENTRA_TOKEN=/d' .env || exit 1
  printf 'AZURE_ENTRA_TOKEN="%s"\n' "$AZURE_ENTRA_TOKEN" >> .env
) && source ./.env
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
(
  # Find the GPT-6 Luna and Sol deployments.
  DEPLOYMENT_NAME_luna=$(az cognitiveservices account deployment list \
    --name "$FOUNDRY_RESOURCE_NAME" \
    --resource-group "$RESOURCE_GROUP" \
    --query "[?properties.model.name=='gpt-6-luna'].name" \
    -o tsv) || exit 1

  DEPLOYMENT_NAME_sol=$(az cognitiveservices account deployment list \
    --name "$FOUNDRY_RESOURCE_NAME" \
    --resource-group "$RESOURCE_GROUP" \
    --query "[?properties.model.name=='gpt-6-sol'].name" \
    -o tsv) || exit 1

  if [[ -z "$DEPLOYMENT_NAME_luna" || -z "$DEPLOYMENT_NAME_sol" ||
        "$DEPLOYMENT_NAME_luna" == *$'\n'* ||
        "$DEPLOYMENT_NAME_sol" == *$'\n'* ]]; then
    echo "Error: Expected exactly one deployment each for GPT-6 Luna and GPT-6 Sol." >&2
    exit 1
  fi

  # Replace the saved values, then print them for verification.
  sed -i '/^DEPLOYMENT_NAME_luna=/d; /^DEPLOYMENT_NAME_sol=/d' .env || exit 1
  printf '\nDEPLOYMENT_NAME_luna="%s"\nDEPLOYMENT_NAME_sol="%s"\n' \
    "$DEPLOYMENT_NAME_luna" "$DEPLOYMENT_NAME_sol" >> .env || exit 1
  grep -E '^(DEPLOYMENT_NAME_luna|DEPLOYMENT_NAME_sol)=' .env
) && source ./.env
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


