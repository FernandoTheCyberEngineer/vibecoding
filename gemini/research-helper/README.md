
## Cyber-Deck // Bookmark Manager v1.8

The **Cyber-Deck // Bookmark Manager** is a single-page, cyberpunk-themed web application designed for high-efficiency bookmark management and integrated **AI-powered research protocols**. It combines local data storage with advanced, real-time knowledge retrieval and data structuring via the Google Gemini API.

---

## ✨ Features in v1.8: The Insight & Harvester Update

This version focuses on deep data analysis and rapid resource scouting, significantly expanding the AI capabilities of the Cyber-Deck.

### 1. Core Data Management & Layout

* **Optimized Layout**: The interface now uses a **2/3 (Data Management) and 1/3 (AI Stream)** grid layout for better focus and utility.
* **Collapsible Notes**: Release notes and bulk input areas are collapsible to save screen space.
* **Single Entry Protocol**: Quickly add a site name, URL, topic, and description.
* **Bulk Data Entry**: Insert multiple links at once using a simple `Name | URL | Topic | Description` pipe-delimited format.
* **Filtering and Sorting**: Effortlessly search and filter your deck by name, URL, topic, and sort links alphabetically (A-Z or Z-A).
* **I/O Operations**: Import and export your entire bookmark database as a standard JSON file for backups or migration.
* **Editing Protocol**: Use the **Edit** button to modify any existing bookmark's details.

### 2. Integrated AI Modules (Gemini API)

* **Data Harvester Protocol (NEW)**: A specialized bot that uses structured output to scout the web for resources on a user-defined topic, returning results formatted as ready-to-inject bookmarks (`Name | URL | Topic | Description`).
* **Topic Insight & Planning (NEW)**: Analyzes all bookmarked resources under a selected topic, providing a summary, suggested keywords, and identifying the top 3 essential resources.
* **General Query Stream**: A powerful general-purpose chatbot for research and knowledge retrieval, grounded with Google Search.
* **CyberSec Architect**: A specialized chatbot restricted to answering queries about **Cybersecurity, IT, Networking, and Software Architecture**.
* **Automated Description Generation**: Use the **GENERATE** button to instantly query Gemini and create a concise, 15-word description for a new link based on its name and URL.
* **Enhanced Output & Metrics**:
    * **Increased Token Limit**: Maximum output length is increased to 10,000 tokens for detailed responses.
    * **Token Metrics**: View input, output, and total token usage for every large chat response.
    * **Multimodal Support**: Chat output supports concatenating text from complex, multimodal API responses, ensuring no truncation.
    * **Chat History Export**: Save the last conversation response to a local `.txt` file for documentation.

---

## 💻 How to Use the Cyber-Deck

### Adding Links

1.  Navigate to the **Data Input Protocol** panel.
2.  Fill in the **Site Name**, **URL**, and **Topic**.
3.  *Optional:* Click **GENERATE** for an AI-created description.
4.  Click **ADD LINK >**.

### Analyzing and Scouting Data (NEW)

| Protocol | Purpose | Location | Steps |
| :--- | :--- | :--- | :--- |
| **Topic Insight** | Summarize and categorize existing bookmarked topics. | **Bookmark Directory** panel. | 1. Select a Topic from the dropdown. 2. Click **ANALYZE**. |
| **Data Harvester** | Scout and inject new, structured resources from the web. | **Data Harvester** tab (far right). | 1. Enter a **Topic to scout**. 2. Set the desired number of sites. 3. Click **SCOUT RESOURCES >**. |

### Searching and Filtering

1.  In the **Bookmark Directory** panel, use the *Search Name or URL* input to perform a full-text search across all bookmark fields.
2.  Use the **Topic** dropdown to narrow the list to a single category (e.g., `AI`, `Dev`, `News`).

### Interacting with Chat Bots

1.  Select the desired tab in the right panel: **General Query**, **CyberSec Architect**, or **Data Harvester**.
2.  Type your question or topic into the input field.
3.  Click the corresponding **INITIATE QUERY >** button.

---

## ⚙️ Technology Protocol

This application is built as a single, self-contained file.

* **Front-End**: Pure HTML5, Vanilla JavaScript (ES Modules).
* **Styling**: Tailwind CSS (loaded via CDN) for a fully responsive, cyberpunk aesthetic.
* **Persistence**: `localStorage` is used to store and manage the bookmark data locally within your browser.
* **AI Integration**: The **Gemini API** (`gemini-2.5-flash-preview-09-2025`) is used for all text generation, structured data output, and web search grounding.

