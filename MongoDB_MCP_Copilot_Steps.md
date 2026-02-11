# MongoDB MCP + GitHub Copilot Demo Setup (Simple Guide)  
  
This guide shows how to quickly set up the **MongoDB MCP Server** with **GitHub Copilot in VS Code** so you can query a MongoDB database directly from Copilot Chat.  
  
  
---  
  
## 1. Prerequisites  
  
### 1.1 Install VS Code  
  
- Download: https://code.visualstudio.com    
- Install for your OS (Windows / macOS / Linux).  
  
### 1.2 Install GitHub Copilot in VS Code  
  
1. Open VS Code.  
2. Go to **Extensions** (`Ctrl+Shift+X` / `Cmd+Shift+X`).  
3. Search for and install:  
   - **GitHub Copilot**  
   - **GitHub Copilot Chat** (if separate in your setup)  
4. Sign in to GitHub and make sure Copilot is enabled.  
  
Docs: https://code.visualstudio.com/docs/copilot/overview  
  
### 1.3 Install Node.js (for running the MCP server)  
  
1. Go to: https://nodejs.org    
2. Download and install the **LTS** version.  
3. Verify in a terminal:  
  
   ```bash  
   node -v  
   npm -v  
   ```  
  
   Both commands should print a version number (no errors).  
  
---  
  
## 2. MongoDB Setup (Atlas Cluster with Sample Data)  
  
You need a MongoDB deployment. For demos, MongoDB Atlas with sample data is easiest.  
  
### 2.1 Create a free Atlas cluster  
  
1. Go to: https://www.mongodb.com/cloud/atlas/register    
2. Create an account (or log in).  
3. Create a **Free** (M0) cluster:  
   - Choose any cloud provider/region.  
   - Wait for the cluster to finish provisioning.  
  
Docs:    
https://www.mongodb.com/docs/atlas/tutorial/deploy-free-tier-cluster/  
  
### 2.2 Load sample data into Atlas  
  
1. In the Atlas UI, go to your cluster.  
2. Click **Browse Collections**.  
3. Click **Add My Own Data** → you should see an option like **Load Sample Dataset**.  
4. Click **Load Sample Dataset** and confirm.  
  
Docs:    
https://www.mongodb.com/docs/atlas/sample-data/  
  
This will create databases like:  
  
- `sample_mflix`  
- `sample_training`  
- `sample_supplies`  
- etc.  
  
### 2.3 Get your Atlas connection string  
  
1. In the Atlas UI, go to your cluster.  
2. Click **Connect**.  
3. Choose **Connect with the MongoDB Shell** or **Drivers**.  
4. Copy the **connection string**, which looks like:  
  
   ```text  
   mongodb+srv://<user>:<password>@<cluster-name>.mongodb.net/?retryWrites=true&w=majority  
   ```  
  
   Replace `<user>` and `<password>` with your database username and password.  
  
Docs:    
https://www.mongodb.com/docs/manual/reference/connection-string/  
  
> Keep this string safe.  
  
---  
  
## 3. Configure MongoDB MCP for GitHub Copilot  
  
We’ll add a simple MCP config so Copilot can start the MongoDB MCP server.  
  
### 3.1 Create or edit `mcp.json`  
  
**Location (VS Code user settings folder):**  
  
- **Windows**    
  `C:\Users\<your-username>\AppData\Roaming\Code\User\mcp.json`  
- **macOS**    
  `~/Library/Application Support/Code/User/mcp.json`  
- **Linux**    
  `~/.config/Code/User/mcp.json`  
  
Create the file if it doesn’t exist.  
  
### 3.2 Minimal `mcp.json` for MongoDB  
  
Paste this into `mcp.json`:  
  
```json  
{  
  "servers": {  
    "mongodb": {  
      "type": "stdio",  
      "command": "npx",  
      "args": [  
        "-y",  
        "mongodb-mcp-server@latest"  
      ],  
      "env": {  
        "MDB_MCP_CONNECTION_STRING": "${input:connection_string}"  
      }  
    }  
  },  
  "inputs": [  
    {  
      "id": "connection_string",  
      "type": "promptString",  
      "description": "MongoDB connection string",  
      "default": "mongodb://localhost:27017"  
    }  
  ]  
}  
```  
  
What this does:  
  
- Defines an MCP server named `mongodb`.  
- Starts it via `npx mongodb-mcp-server@latest`.  
- Asks you once for `connection_string` (your MongoDB URI).  
- Allows **read and write** operations (no read-only flag).  
  
For Atlas, you’ll paste your `mongodb+srv://...` URI when prompted.  
  
---  
  
## 4. Start VS Code and Connect MCP to MongoDB  
  
1. **Close all** VS Code windows.  
2. Reopen VS Code.  
3. Open any folder / workspace.  
4. Open **Copilot Chat** (icon on the left).  
5. The first time the `mongodb` MCP server is used, VS Code will prompt for:  
   - `connection_string` → paste your MongoDB connection string (Atlas or local).  
  
Example for Atlas:  
  
```text  
mongodb+srv://<user>:<password>@<cluster-name>.mongodb.net/?retryWrites=true&w=majority  
```  
  
Click OK/Save when done.  
  
---  
  
## 5. Test Prompt  
  
Use this prompt in **Copilot Chat** to verify everything is working:  
  
```text  
Using the "mongodb" MCP server, do the following:  
  
1. List all databases in my MongoDB deployment.  
2. In the "sample_mflix" database, list all collections.  
3. From the "sample_mflix.movies" collection, show 5 example documents  
   and briefly describe what kind of data this collection stores.  
```  
  
If everything is set up correctly, Copilot should:  
  
- Use the `mongodb` MCP server.  
- List databases (including `sample_mflix`).  
- List collections in `sample_mflix`.  
- Show sample documents from `sample_mflix.movies` and summarize them.  
  
---  
  
## 6. Optional: Simple Write Test (Products Collection)  
  
If you want to test writes (on non-production data), use this prompt:  
  
```text  
Using the "mongodb" MCP server, in a database called "sample_store":  
  
1. Create a collection named "products" if it does not exist.  
2. Insert several sample documents with fields:  
   - name (string)  
   - price (number)  
   - category (string)  
   - quantity (number)  
   - inStock (boolean)  
3. Then list the documents you just inserted.  
```  
  
You should see MCP:  
  
- Create the collection.  
- Insert documents.  
- Return the inserted data.  
  
---  
  
## 7. Summary  
  
For the demo, participants need:  
  
1. **VS Code** with **GitHub Copilot + Copilot Chat**.  
2. **Node.js (LTS)** installed.  
3. A **MongoDB Atlas cluster** with **sample data loaded**.  
4. A simple `mcp.json` configured with the `mongodb` MCP server.  
  
Once that’s done, you can run the test prompt above to confirm everything is working.  
  
```
