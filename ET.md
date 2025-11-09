## 🧾 **Summary: End Term Quiz – Tools in Data Science (TDS)**

**Total Questions: 40 | Total Marks: 40** | 2025 Apr13: IIT M FN EXAM QDF2

---

# 🧠 **Tools in Data Science — Full 40-Question Set with Options, Answers & Explanations**

---

## 🧩 **Section 1: Data Cleaning, Excel & Python**

---


### **Q2.**

In Excel “Text to Columns”, how do you prevent numbers from converting into dates?

**A.** Use Data → Convert to Range
**B.** Format cells as Text before splitting
**C.** Use Find and Replace
**D.** Wrap the numbers in quotes

✅ **Answer:** B — Format cells as Text before splitting
💡 Formatting as text preserves values like `03-04` as literal text, not `03-Apr`.

---

### **Q3.**

Which Python keyword ensures cleanup code always runs even if an error occurs?

**A.** except
**B.** finally
**C.** continue
**D.** raise

✅ **Answer:** B — finally
💡 The `finally` block executes regardless of exceptions or returns.

---

### **Q4.**

In Pandas, which method counts unique values in a Series or column?

**A.** `.unique()`
**B.** `.nunique()`
**C.** `.value_counts()`
**D.** `.count_unique()`

✅ **Answer:** B — `.nunique()`
💡 `.nunique()` returns the number of distinct entries.

---

### **Q5.**

What is the purpose of the `.gitignore` file?

**A.** To delete unnecessary files
**B.** To tell Git which files to ignore
**C.** To store user credentials
**D.** To rename commit history

✅ **Answer:** B — Tell Git which files to ignore
💡 Prevents tracking build artifacts, temporary, or secret files.

---

### **Q6.**

Which Chrome DevTools tab inspects **API requests and responses**?

**A.** Console
**B.** Elements
**C.** Network
**D.** Sources

✅ **Answer:** C — Network
💡 The Network tab records HTTP requests and responses.

---

### **Q7.**

If your p-value = 0.03 and α = 0.05, what’s the result?

**A.** Accept null hypothesis
**B.** Reject null hypothesis
**C.** Data is inconclusive
**D.** Run test again

✅ **Answer:** B — Reject null hypothesis
💡 p < 0.05 ⇒ statistically significant result.

---

### **Q8.**

How to merge similar but inconsistent text entries like *“IBM Ltd”* and *“I.B.M Limited”*?

**A.** Manual editing
**B.** Excel Find-Replace
**C.** OpenRefine clustering
**D.** Remove punctuation in Python

✅ **Answer:** C — OpenRefine clustering
💡 OpenRefine uses fuzzy matching to merge similar text entries.

---

## ⚙️ **Section 2: Tools & APIs**

---

### **Q9.**

Which DevTools tab shows page load times and file requests?

**A.** Application
**B.** Network
**C.** Console
**D.** Memory

✅ **Answer:** B — Network
💡 The Network tab tracks request sizes, response times, and dependencies.

---

### **Q10.**

Which is *not* a typical IDE feature?

**A.** Syntax highlighting
**B.** Debugging tools
**C.** Hardware virtualization
**D.** Code completion

✅ **Answer:** C — Hardware virtualization
💡 IDEs provide code-related tools, not hardware emulation.

---

### **Q11.**

Kumu is used for:

**A.** Spreadsheet analysis
**B.** System maps and relationship visualization
**C.** Version control
**D.** API testing

✅ **Answer:** B — System maps and relationship visualization
💡 Kumu helps visualize connections and networks between entities.

---

### **Q12.**

Which HTTP method is *idempotent* (repeated calls have the same effect)?

**A.** POST
**B.** PUT
**C.** PATCH
**D.** CONNECT

✅ **Answer:** B — PUT
💡 PUT overwrites a resource completely; repeating it doesn’t change the result.

---

### **Q13.**

Which combination of libraries is best for geographic visualization in Python?

**A.** TensorFlow, NumPy, OpenCV
**B.** Seaborn, Pandas, Matplotlib
**C.** Geopandas, Shapely, Folium
**D.** BeautifulSoup, Requests, PyQuery

✅ **Answer:** C — Geopandas, Shapely, Folium
💡 They handle spatial data, geometry, and interactive maps.

---

## 🤖 **Section 3: LLM & Prompt Engineering (Sarah’s Paper)**

---

### **Q14.**

Sarah uses an LLM to help draft which kind of document?

**A.** Legal contract
**B.** Renewable energy research paper
**C.** Social media post
**D.** Financial audit

✅ **Answer:** B — Renewable energy research paper
💡 The scenario sets Sarah’s academic writing context.

---

### **Q15.**

What does the **system prompt** control in an LLM?

**A.** The training dataset
**B.** The API rate limit
**C.** Model role and tone
**D.** Output tokens

✅ **Answer:** C — Model role and tone
💡 Example: “You are a helpful research assistant.”

---

### **Q16.**

LLM cost depends mainly on:

**A.** Number of users
**B.** GPU type
**C.** Total tokens processed
**D.** Prompt complexity

✅ **Answer:** C — Total tokens processed
💡 Pricing is per-token (input + output combined).

---

### **Q17.**

A well-structured LLM prompt should be:

**A.** Long and vague
**B.** Specific and contextual
**C.** Randomly generated
**D.** Minimalistic

✅ **Answer:** B — Specific and contextual
💡 The more context, the better the model’s accuracy.

---

## 🚒 **Section 4: Route Optimization & Logs (Wildfire Scenario)**

---

### **Q18.**

What’s the data science task described in the wildfire scenario?

**A.** Route optimization for evacuation
**B.** Sentiment analysis
**C.** Image classification
**D.** Text summarization

✅ **Answer:** A — Route optimization
💡 Involves graph algorithms for shortest path selection.

---

### **Q19.**

Which command updates your local Git repo with remote changes?

**A.** git fetch
**B.** git pull
**C.** git commit
**D.** git push

✅ **Answer:** B — git pull
💡 Combines fetch + merge from remote repository.

---

### **Q20.**

Which command-line tool finds lines containing “Pine Ridge” in a log file?

**A.** awk Pine Ridge
**B.** tail Pine Ridge
**C.** grep "Pine Ridge" logs.txt
**D.** find Pine Ridge logs

✅ **Answer:** C — grep "Pine Ridge" logs.txt
💡 `grep` searches for text patterns inside files.

---

### **Q21.**

What ensures consistent deployment across environments?

**A.** Manual scripts
**B.** Containers (e.g., Docker)
**C.** Text files
**D.** Git reset

✅ **Answer:** B — Containers
💡 Docker ensures the same environment on all systems.
---

## 🧾 **Section 5: Data Cleaning, Transformation & Excel**

---

### **Q22.**

In Excel, what’s the best way to **remove spaces before or after** a text entry?

**A.** LEFT()
**B.** TRIM()
**C.** CLEAN()
**D.** SUBSTITUTE()

✅ **Answer:** B — TRIM()
💡 The `TRIM()` function removes all leading and trailing spaces.

---

### **Q23.**

Your Excel column “Revenue” shows values like “USD 1,200” or “$950”.
How do you convert these to clean numbers?

**A.** Use Find & Replace to remove text and commas
**B.** Change cell format to Currency
**C.** Use VALUE() directly
**D.** Multiply by 1

✅ **Answer:** A — Find & Replace text and commas
💡 Remove symbols and commas first, then convert text to numbers using VALUE().

---

### **Q24.**

A cell contains: `"Operations|TeamA|2024 Q3"`.
Which Excel function extracts `"Operations"`?

**A.** LEFT(A1, FIND("|", A1)-1)
**B.** MID(A1,2,5)
**C.** TEXTBEFORE(A1, "|")
**D.** SPLIT(A1, "|")[0]

✅ **Answer:** C — TEXTBEFORE(A1, "|")
💡 New Excel 365 function that easily extracts text before a delimiter.

---

### **Q25.**

In the Orbit Commerce workbook, if `Expense` is blank or “USD TBD”, you should:

**A.** Leave it blank
**B.** Fill with 37% of the Revenue value
**C.** Replace with 0
**D.** Delete that record

✅ **Answer:** B — Fill with 37% of Revenue
💡 As per the task rule: missing or TBD expenses = 37% × Revenue.

---

### **Q26.**

A “Quarter” entry like `2024 Q3` should be converted to:

**A.** The first day of Q3 (1 Jul 2024)
**B.** The middle of Q3
**C.** The last day of Q3 (30 Sep 2024)
**D.** Any random date in Q3

✅ **Answer:** C — Last day of Q3
💡 Each quarter ends: Q1–Mar 31, Q2–Jun 30, Q3–Sep 30, Q4–Dec 31.

---

### **Q27.**

To standardize region names (e.g., “N. America” → “North America”), use:

**A.** CONCATENATE()
**B.** VLOOKUP() with mapping table
**C.** SUBSTITUTE() with manual list
**D.** Text to Columns

✅ **Answer:** B — VLOOKUP() with mapping
💡 VLOOKUP or XLOOKUP allows replacing aliases with canonical values.

---

### **Q28.**

After cleaning, to compute **Variance = Revenue − Expense**, which formula works?

**A.** `=SUM(B2 - C2)`
**B.** `=B2 - C2`
**C.** `=IF(B2>C2,B2-C2,C2-B2)`
**D.** `=ABS(B2-C2)`

✅ **Answer:** B — `=B2 - C2`
💡 Simple arithmetic difference, negative values indicate overspend.

---

---

## 🔍 **Section 6: Data Analysis & Forecasting**

---

### **Q29.**

Which type of time series model predicts **future sales from past patterns**?

**A.** ARIMA
**B.** K-Means
**C.** PCA
**D.** Naïve Bayes

✅ **Answer:** A — ARIMA
💡 ARIMA (AutoRegressive Integrated Moving Average) handles trend + seasonality.

---

### **Q30.**

The “Integrated” (I) term in ARIMA handles:

**A.** Trend removal through differencing
**B.** Autocorrelation
**C.** Random noise
**D.** Feature scaling

✅ **Answer:** A — Trend removal
💡 Differencing removes trends to stabilize the mean.

---

### **Q31.**

Which chart best shows **actual vs forecast** comparison?

**A.** Histogram
**B.** Line chart
**C.** Scatter plot
**D.** Box plot

✅ **Answer:** B — Line chart
💡 Overlaying forecast and actual values on a timeline helps visualize accuracy.

---

### **Q32.**

You test 10 models and pick the one with the **lowest RMSE**. What are you minimizing?

**A.** Mean prediction error squared
**B.** Mean squared error’s root
**C.** Log loss
**D.** Accuracy

✅ **Answer:** B — RMSE = Root Mean Squared Error
💡 Measures how close predictions are to actual continuous values.

---

---

## 🧮 **Section 7: Git, DevOps & Automation**

---

### **Q33.**

Which Git command shows file change history line-by-line?

**A.** git diff
**B.** git log
**C.** git blame
**D.** git show

✅ **Answer:** C — git blame
💡 Displays which commit and author last modified each line.

---

### **Q34.**

If two users commit on the same line, what happens during merge?

**A.** Auto merge
**B.** Conflict occurs
**C.** Push rejected permanently
**D.** Remote deleted

✅ **Answer:** B — Conflict occurs
💡 Git flags both edits so the user must resolve manually.

---

### **Q35.**

Continuous Integration (CI) tools like GitHub Actions help:

**A.** Manually copy files
**B.** Automate build & test pipeline
**C.** Delete unused branches
**D.** Change code syntax

✅ **Answer:** B — Automate build/test
💡 CI ensures code integrity before merging into production.

---

---

## 🗺️ **Section 8: Network, Route & Optimization**

---

### **Q36.**

Which algorithm connects all cities at minimum total cost?

**A.** Dijkstra
**B.** Kruskal
**C.** DFS
**D.** BFS

✅ **Answer:** B — Kruskal
💡 Kruskal builds a **Minimum Spanning Tree (MST)** efficiently.

---

### **Q37.**

In logistics routing, “each node is visited exactly once” defines:

**A.** Minimum Spanning Tree
**B.** Traveling Salesman Problem (TSP)
**C.** Breadth-first traversal
**D.** K-Means cluster

✅ **Answer:** B — Traveling Salesman Problem
💡 TSP minimizes total route cost visiting all nodes once.

---

### **Q38.**

If missing data is random and small in volume, which method is best?

**A.** Drop missing rows
**B.** Replace with zero
**C.** Fill with mean or model-imputed values
**D.** Ignore completely

✅ **Answer:** C — Impute
💡 Imputation preserves dataset size while handling gaps intelligently.

---

---

## 🤖 **Section 9: AI, Ethics & Explainability**

---

### **Q39.**

Why is model **explainability** important in business AI?

**A.** It improves visual design
**B.** It allows debugging and trust in predictions
**C.** It makes training faster
**D.** It hides sensitive info

✅ **Answer:** B — Trust & debugging
💡 Explainability helps stakeholders understand how predictions are made.

---

### **Q40.**

Which term describes a model performing well on training data but poorly on new data?

**A.** Underfitting
**B.** Overfitting
**C.** Regularization
**D.** Normalization

✅ **Answer:** B — Overfitting
💡 Overfitting = memorization, not generalization.

---


## 🧮 **TDS Exam Section (19 Questions with Answers & Explanations)**

---

### **Q408.**

**Question:**
Are you sure you have to write the exam for this subject “Diploma Level: Tools in Data Science”?

**Options:**
1️⃣ YES
2️⃣ NO

✅ **Answer:** 1️⃣ **YES**
💡 **Explanation:** It’s just a confirmation check to ensure you’re writing the correct subject. Choose *YES* if your hall ticket lists “Tools in Data Science.”

---

### **Q409.**

**Question:**
The analysis metric *slope* can be observed through which of the following ways?

**Options:**
1️⃣ Trend Line in Line Chart
2️⃣ SLOPE function
3️⃣ None of these

✅ **Answer:** 1️⃣ & 2️⃣ (**Trend Line in Line Chart**, **SLOPE function**)
💡 **Explanation:** You can find the *slope* of a trend visually via a line chart (trend line), or numerically using Excel’s `=SLOPE()` function.

---

### **Q410.**

**Question:**
Find all possible category values inside a Pandas DataFrame column `book` (DataFrame name = `data_df`).

**Options:**
1️⃣ `data_df.book.unique()`
2️⃣ `data_df.book.category_name()`
3️⃣ `data_df['book'].distinct()`
4️⃣ `data_df['book'].unique()`

✅ **Answer:** 1️⃣ & 4️⃣
💡 **Explanation:** Both `data_df.book.unique()` and `data_df['book'].unique()` correctly return the unique category values of a column.

---

### **Q411.**

**Question:**
Under which part of Inspect Element (DevTools) can you find **cookie information**?

**Options:**
1️⃣ Elements
2️⃣ Network
3️⃣ Source
4️⃣ Application

✅ **Answer:** 4️⃣ **Application**
💡 **Explanation:** In Chrome DevTools, cookies are visible under the **Application → Storage → Cookies** section.

---

### **Q412.**

**Question:**
Which of these are Python libraries specifically useful for **Geospatial analysis**?

**Options:**
1️⃣ Geopandas
2️⃣ QGIS
3️⃣ Folium
4️⃣ OpenStreetMap

✅ **Answer:** 1️⃣ **Geopandas**, 3️⃣ **Folium**
💡 **Explanation:**

* **Geopandas:** spatial data manipulation
* **Folium:** map visualization
* **QGIS:** standalone software, not a Python library
* **OpenStreetMap:** data source, not a library

---

### **Q413.**

**Question:**
Purpose of `"st.button()"` in Streamlit?

**Options:**
1️⃣ Adds a button to trigger an action
2️⃣ Displays app status
3️⃣ Resets input fields
4️⃣ Turns app into full-screen mode

✅ **Answer:** 1️⃣
💡 **Explanation:** `st.button("Click me")` creates a clickable button that returns `True` when pressed — used to trigger functions or events.

---

### **Q414.**

**Question:**
In Excel “Text to Columns”, what happens if you select **Delimited** but choose **no delimiter**?

**Options:**
1️⃣ Split based on spaces
2️⃣ Not split (unchanged)
3️⃣ Error message
4️⃣ Split into individual characters

✅ **Answer:** 2️⃣
💡 **Explanation:** Without a delimiter, Excel won’t know where to split → the text stays unchanged.

---

### **Q415.**

**Question:**
You want ARIMA model with 4 autoregression lags, differencing = 1, moving average = 0.

**Options:**
1️⃣ ARIMA(..., trend=(4,1,0))
2️⃣ ARIMA(..., order=(4,1,0))
3️⃣ ARIMA(..., order=(0,4,1))
4️⃣ ARIMA(..., trend=(0,4,1))

✅ **Answer:** 2️⃣
💡 **Explanation:** ARIMA uses the format `(p, d, q)` →

* p = autoregressive terms = 4
* d = differencing = 1
* q = moving average = 0
  → `ARIMA(..., order=(4,1,0))`

---

### **Q416.**

**Question:**
K-Means is sensitive to initial centroids. Which parameter helps mitigate this?

**Options:**
1️⃣ algorithm
2️⃣ max_iter
3️⃣ n_clusters
4️⃣ n_init

✅ **Answer:** 4️⃣ **n_init**
💡 **Explanation:** `n_init` runs K-Means multiple times with different centroid seeds and picks the best run — reduces sensitivity to initialization.

---

### **Q417.**

**Question:**
If p-value < 0.05, what does it mean?

**Options:**
1️⃣ No relationship
2️⃣ Inconclusive
3️⃣ Relationship is statistically significant
4️⃣ Model is overfitting

✅ **Answer:** 3️⃣
💡 **Explanation:** p < 0.05 → reject null hypothesis → there is **statistical significance** between variables.

---

### **Q418.**

**Question:**
What is OpenRefine used for?

**Options:**
1️⃣ Data cleaning and transformation
2️⃣ Data compression
3️⃣ Real-time analysis
4️⃣ Open source refined data

✅ **Answer:** 1️⃣
💡 **Explanation:** OpenRefine is a data cleaning and transformation tool — ideal for standardizing messy datasets.

---

### **Q419.**

**Question:**
Subjectivity score ranges between -1 to +1.

**Options:**
1️⃣ TRUE
2️⃣ FALSE

✅ **Answer:** 2️⃣ **FALSE**
💡 **Explanation:**

* **Polarity** ranges from -1 to +1 (sentiment)
* **Subjectivity** ranges from **0 to 1** (objectivity → subjectivity).

---

### **Q420.**

**Question:**
Which Chrome DevTools tab shows API calls on a website?

**Options:**
1️⃣ Elements
2️⃣ Console
3️⃣ Sources
4️⃣ Network
5️⃣ APILogs

✅ **Answer:** 4️⃣ **Network**
💡 **Explanation:** All HTTP requests (including API calls) are logged in the **Network** tab.

---

### **Q421.**

**Question:**
How can you access Chrome DevTools?

**Options:**
1️⃣ Right click → View page-source
2️⃣ Right click → Inspect
3️⃣ Settings → More Tools → Developer Tools
4️⃣ Settings → Extensions → Search devtools

✅ **Answer:** 2️⃣ & 3️⃣
💡 **Explanation:** Both *Inspect* and *Developer Tools* under Settings open Chrome DevTools.

---

### **Q422.**

**Question:**
Nominatim can output the **type of place** for every latitude-longitude.

**Options:**
1️⃣ TRUE
2️⃣ FALSE

✅ **Answer:** 1️⃣ **TRUE**
💡 **Explanation:** Nominatim (from OpenStreetMap) reverse geocodes coordinates and provides place type (city, suburb, road, etc.).

---

### **Q423.**

**Question:**
Streamlit command to add text to the interface?

**Options:**
1️⃣ st.add_text()
2️⃣ st.text()
3️⃣ st.insert_text()
4️⃣ st.display_text()

✅ **Answer:** 2️⃣ **st.text()**
💡 **Explanation:** `st.text("Hello World")` displays fixed text content in a Streamlit app.

---

### **Q424.**

**Question:**
What is a **Tableau Workbook**?

**Options:**
1️⃣ Excel workbook
2️⃣ Tableau file containing sheets, dashboards, and stories
3️⃣ Spreadsheet in Tableau
4️⃣ Summary of visualizations

✅ **Answer:** 2️⃣
💡 **Explanation:** A Tableau Workbook (`.twb` / `.twbx`) stores all Tableau components — sheets, dashboards, and stories.

---

### **Q425.**

**Question:**
How can you change the calculation performed in the “Values” area of a Pivot Table?

**Options:**
1️⃣ By selecting from “Summarize Values by” in “Value Field Settings”
2️⃣ Right-click cell → Change Calculation
3️⃣ Drag a new field into Values area
4️⃣ Adjust cell formatting

✅ **Answer:** 1️⃣
💡 **Explanation:**
Right-click a PivotTable value → **Value Field Settings → Summarize Values By (Sum, Count, Avg, etc.)**

---

### **Q426.**

**Question:**
Using cross-validation, ideal K = 6. Friend guesses K = 2 (no CV). His model will:

**Options:**
1️⃣ higher bias
2️⃣ higher variance
3️⃣ lower bias
4️⃣ lower variance
5️⃣ overfit
6️⃣ underfit

✅ **Answer:** 2️⃣ & 5️⃣ (**higher variance**, **overfit**)
💡 **Explanation:**

* Lower K (e.g., 2) → model too flexible, fits training noise → **low bias, high variance** → **overfitting**.

---

Absolutely ✅ — here’s a clean and complete **tabular summary** of the **most repeated & high-weightage topics** from your *Diploma Level: Tools in Data Science* exam, including definitions, examples, and key uses.

---

## 📊 **Topic-Wise Summary Table – Tools in Data Science (Most Repeated Topics)**

| **Topic Area**                  | **Key Concepts**        | **Purpose / What It Does**               | **Example / Formula / Code**                      | **Remarks / Notes**                                |
| ------------------------------- | ----------------------- | ---------------------------------------- | ------------------------------------------------- | -------------------------------------------------- |
| **Python (Pandas)**             | `.unique()`             | Finds all distinct values in a column    | `data_df['book'].unique()`                        | Used for data cleaning, category analysis          |
| **Python (Geospatial)**         | GeoPandas, Folium       | Handles and visualizes geographical data | `import folium; folium.Map(location=[28.6,77.2])` | GeoPandas = spatial analysis, Folium = map visuals |
| **Machine Learning (KNN)**      | Bias–Variance trade-off | Adjusts model generalization via K value | Small K → overfit; Large K → underfit             | Cross-validation finds best K                      |
| **Time Series (ARIMA)**         | ARIMA(p,d,q)            | Forecasts time-dependent data            | `ARIMA(data, order=(4,1,0))`                      | AR:4 lags, Diff:1, MA:0                            |
| **Clustering (KMeans)**         | `n_init` parameter      | Reduces randomness in centroid selection | `KMeans(n_clusters=3, n_init=10)`                 | Runs multiple times for best solution              |
| **Excel – SLOPE Function**      | Measures rate of change | Finds Y change per X unit                | `=SLOPE(Y-range, X-range)`                        | Used for trend analysis                            |
| **Excel – WEEKNUM**             | Finds week number       | Converts date to week number             | `=WEEKNUM(A1, 1)`                                 | 1 = Sunday start, 2 = Monday start                 |
| **Excel – Text to Columns**     | Splits text fields      | Breaks cell text into columns            | Use “Delimited” with separator                    | If no delimiter chosen → no split                  |
| **Excel – Pivot Table**         | Summarize values        | Changes summary function                 | “Value Field Settings → Summarize Values by”      | Used for Sum, Avg, Count, etc.                     |
| **Chrome DevTools – Cookies**   | Application tab         | Shows cookie data for websites           | Inspect → Application → Cookies                   | Used for debugging, authentication                 |
| **Chrome DevTools – API Calls** | Network tab             | Shows web API requests                   | Inspect → Network                                 | Used for data scraping and analysis                |
| **Chrome DevTools – Access**    | Shortcut or menu        | Opens DevTools                           | Right-click → Inspect or Ctrl+Shift+I             | Essential for front-end debugging                  |
| **Streamlit – Text**            | Display text in app     | Adds static text to app                  | `st.text("Hello!")`                               | Used in UI creation                                |
| **Streamlit – Button**          | Adds interactivity      | Triggers user action                     | `if st.button("Run"): ...`                        | Executes function when clicked                     |
| **Data Cleaning Tool**          | OpenRefine              | Cleans messy data, normalizes text       | GUI tool, no code                                 | Used before analysis/import                        |
| **Visualization Tool**          | Tableau Workbook        | Stores dashboards & sheets               | `.twb` / `.twbx` file                             | Contains visuals, data connections                 |
| **Geospatial (Nominatim)**      | Reverse geocoding       | Finds place type from lat-long           | Nominatim API                                     | Returns city/village type                          |
| **Statistics – P-value**        | Significance test       | Tests if relation exists                 | p < 0.05 → significant                            | Reject null hypothesis if true                     |
| **Network Tool**                | Kumu (from, to)         | Defines connections                      | Columns: `from`, `to`                             | Used in network mapping                            |
| **Administrative**              | Exam confirmation       | Verifies subject correctness             | Answer: YES                                       | Procedural, not graded                             |

---

## 🧠 **Topic Frequency & Importance Summary**

| **Rank** | **Topic Group**                   | **No. of Questions** | **Approx. Weightage** | **Exam Importance** |
| -------- | --------------------------------- | -------------------- | --------------------- | ------------------- |
| 1️⃣      | Python for Data Science & ML      | 5                    | 25%                   | ⭐⭐⭐⭐                |
| 2️⃣      | Excel / Spreadsheet Tools         | 4                    | 20%                   | ⭐⭐⭐⭐                |
| 3️⃣      | Chrome DevTools / Web Tools       | 3                    | 12%                   | ⭐⭐⭐                 |
| 4️⃣      | Streamlit Framework               | 2                    | 8%                    | ⭐⭐⭐                 |
| 5️⃣      | Geospatial + Data Cleaning        | 2                    | 6%                    | ⭐⭐                  |
| 6️⃣      | Statistics (Regression / p-value) | 1                    | 5%                    | ⭐⭐                  |
| 7️⃣      | Visualization (Tableau)           | 1                    | 4%                    | ⭐⭐                  |
| 8️⃣      | Miscellaneous / Admin / Kumu      | 2                    | 5%                    | ⭐                   |

---

### ✅ **Key Takeaways for Exam Prep**

* 🔹 Focus **Python + Excel (45%)** — highest repeat areas.
* 🔹 Practice **Streamlit syntax** & **DevTools tabs** (quick marks).
* 🔹 Remember small conceptual tools — **OpenRefine**, **Tableau**, **Kumu**.
* 🔹 Expect practical usage questions, not pure theory.

---
