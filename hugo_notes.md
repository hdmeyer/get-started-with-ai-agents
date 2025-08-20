  (✓) Done: Deploying service api_and_frontend
  - Endpoint: https://ca-api-fbct774hkecks.blackmeadow-e40a5768.swedencentral.azurecontainerapps.io

  💡 (Optional) To setup username and password for the web application, run './scripts/setup_credential.sh'.


Observe logs:
az containerapp logs show --name ca-api-fbct774hkecks --resource-group rg-get_started_agents --follow

Get env variables:
az containerapp show -g rg-get_started_agents -n ca-api-fbct774hkecks --query "properties.template.containers[0].env"

  # improvements:

  I want to develop the following:
- Add another agent to this setup to have a multiagent running example.
- Can you create another agent, minimizing at most the changes in existing files, and focusing on creating new files where needed, keeping as optional the usage of the multi-agent setup based on configuration environment variables when deploying the application.
- The second agent can live in the same container app
- The second agent should simulate a purchase of one of the products, so when the customer asks to purchase a product, the main (current agent) should delegate and simulate a purchase capturing information from the customer like address and name, and emphasise that for now we accept only payments once items have been delivered by scanning a QR that is shipped with the product. 
- Please create also a new readme_multi_agent.md and refer to it in the same way that we refer to extended configurations in the deployment.md file. 
- Please unitest your additions by creating a simple test in the tests folder. 