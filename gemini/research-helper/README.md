# Cyber-Deck // Bookmark Manager v1.5

The **Cyber-Deck // Bookmark Manager** is a single-page, cyberpunk-themed web application designed for high-efficiency bookmark management and integrated AI-powered research. It combines local data storage with real-time knowledge retrieval via the Google Gemini API.

## ✨ Features in v1.5: The Collaboration Update

This version focuses on enhanced utility and AI specialization.

### 1. Core Data Management

* **Single Entry Protocol:** Quickly add a site name, URL, topic, and description.

* **Bulk Data Entry:** Insert multiple links at once using a simple `Name | URL | Topic | Description` pipe-delimited format.

* **Filtering and Sorting:** Effortlessly search and filter your deck by name, URL, topic, and sort links alphabetically (A-Z or Z-A).

* **I/O Operations:** Import and export your entire bookmark database as a standard JSON file for backups or migration.

* **Editing Protocol:** Use the **Edit** button to modify any existing bookmark's details.

### 2. Integrated AI Modules (Gemini API)

* **General Query Stream:** A powerful general-purpose chatbot for research and knowledge retrieval, grounded with Google Search.

* **CyberSec Architect:** A specialized chatbot restricted to answering queries about **Cybersecurity, IT, Networking, and Software Architecture**. It returns an "OFF-TOPIC" message for unrelated queries.

* **Automated Description Generation:** Use the **GENERATE** button to instantly query Gemini and create a concise, 15-word description for a new link based on its name and URL.

* **Token Metrics:** View input, output, and total token usage for every large chat response.

* **Chat History Export:** Save the last conversation response to a local `.txt` file for documentation.

## 💻 How to Use the Cyber-Deck

### Adding Links

1. Navigate to the **Data Input Protocol** panel on the left.

2. Fill in the **Site Name**, **URL**, and **Topic**.

3. *Optional:* Enter a **Description** manually, or click **GENERATE** to let the AI create one for you.

4. Click **ADD LINK >**.

### Searching and Filtering

1. In the **Bookmark Directory** panel, use the **Search Name or URL** input to perform a full-text search across all bookmark fields.

2. Use the **Topic** dropdown to narrow the list to a single category (e.g., `AI`, `Dev`, `News`).

### Interacting with the AI

1. Select the desired tab in the right panel: **General Query (Gemini)** or **CyberSec Architect**.

2. Type your question into the input field.

3. Click **INITIATE QUERY >** (or **INITIATE ARCHITECT QUERY >**).

4. The response will appear in the output window, with a visual indicator for the active bot and usage metrics displayed at the bottom.

## ⚙️ Technology Protocol

This application is built as a single, self-contained file.

* **Front-End:** Pure HTML5, Vanilla JavaScript (ES Modules).

* **Styling:** Tailwind CSS (loaded via CDN) for a fully responsive, cyberpunk aesthetic.

* **Persistence:** `localStorage` is used to store and manage the bookmark data locally within your browser.

* **AI Integration:** The **Gemini API** is used for real-time text generation, summarization, and specialized chatbot persona execution.

