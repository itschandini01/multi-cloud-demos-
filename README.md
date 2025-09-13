provider "aws" {
  region = "us-east-1"
}

resource "aws_s3_bucket" "frontend_bucket" {
  bucket = "my-multi-cloud-demo-frontend-12345"  # Use a unique bucket name
  acl    = "public-read"

  website {
    index_document = "index.html"
    error_document = "error.html"
  }
}

resource "aws_s3_bucket_object" "index" {
  bucket = aws_s3_bucket.frontend_bucket.id
  key    = "index.html"
  source = "frontend/index.html"  # Your local file path to the frontend HTML
  acl    = "public-read"
  content_type = "text/html"
}





index.html 
<!DOCTYPE html>
<html>
<head>
  <title>Multi-Cloud Demo</title>
</head>
<body>
  <h1>Welcome to Multi-Cloud Demo!</h1>
  <p>This frontend is hosted on AWS S3.</p>
  <button onclick="callBackend()">Call Azure Function</button>
  <p id="response"></p>

  <script>
    async function callBackend() {
      const response = await fetch('https://<your-azure-function-url>/api/hello');
      const data = await response.json();
      document.getElementById('response').innerText = data.message;
    }
  </script>
</body>
</html>



azure_function 
module.exports = async function (context, req) {
    context.res = {
        status: 200,
        body: { message: "Hello from Azure Functions!" },
        headers: { 'Content-Type': 'application/json' }
    };
};


function.json 
{
  "bindings": [
    {
      "authLevel": "anonymous",
      "type": "httpTrigger",
      "direction": "in",
      "name": "req",
      "methods": ["get"]
    },
    {
      "type": "http",
      "direction": "out",
      "name": "res"
    }
  ]
}

azure function 
provider "azurerm" {
  features {}
}

resource "azurerm_resource_group" "rg" {
  name     = "multi-cloud-demo-rg"
  location = "East US"
}

resource "azurerm_storage_account" "storage" {
  name                     = "multicldemostorage"
  resource_group_name      = azurerm_resource_group.rg.name
  location                 = azurerm_resource_group.rg.location
  account_tier             = "Standard"
  account_replication_type = "LRS"
}

resource "azurerm_app_service_plan" "plan" {
  name                = "multi-cloud-demo-plan"
  location            = azurerm_resource_group.rg.location
  resource_group_name = azurerm_resource_group.rg.name
  kind                = "FunctionApp"
  sku {
    tier = "Dynamic"
    size = "Y1"
  }
}

resource "azurerm_function_app" "function" {
  name                       = "multi-cloud-demo-function"
  location                   = azurerm_resource_group.rg.location
  resource_group_name        = azurerm_resource_group.rg.name
  app_service_plan_id        = azurerm_app_service_plan.plan.id
  storage_account_name       = azurerm_storage_account.storage.name
  storage_account_access_key = azurerm_storage_account.storage.primary_access_key
  version                    = "~3"

  app_settings = {
    FUNCTIONS_WORKER_RUNTIME = "node"
    WEBSITE_RUN_FROM_PACKAGE = "1"
  }
}

