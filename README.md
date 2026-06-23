# 💰 AI Finance Tracker

An intelligent finance management application built using **Python**, **Streamlit**, and **Groq LLM API** that helps users analyze, track, and understand their financial data from **CSV** and **Excel files**.

The application provides automated financial insights, expense analysis, spending trends, visualizations, and AI-powered financial assistance through natural language conversations.

---

## 🚀 Features

### 📂 File Upload Support

* Upload CSV files
* Upload Excel (.xlsx) files
* Automatic data loading and preprocessing

### 📊 Financial Analysis

* Total Income Calculation
* Total Expense Tracking
* Savings Analysis
* Category-wise Expense Breakdown
* Monthly Spending Summary
* Transaction Insights

### 📈 Interactive Visualizations

* Expense Distribution Charts
* Income vs Expense Comparison
* Monthly Trend Analysis
* Category Spending Graphs
* Financial Performance Dashboard

### 🤖 AI-Powered Finance Assistant

Using the **Groq API**, users can:

* Ask questions about their financial data
* Get spending insights
* Identify unusual expenses
* Receive budget recommendations
* Understand saving opportunities
* Generate financial summaries

Examples:

> "Where am I spending the most money?"

> "What are my top 5 expense categories?"

> "Give me suggestions to reduce expenses."

> "Analyze my financial performance for this month."

### ⚡ Real-Time Dashboard

* Instant financial metrics
* Dynamic chart updates
* Interactive user interface powered by Streamlit

---

## 🛠️ Tech Stack

| Technology | Purpose                       |
| ---------- | ----------------------------- |
| Python     | Core Programming Language     |
| Streamlit  | Frontend & Dashboard          |
| Pandas     | Data Processing               |
| OpenPyXL   | Excel File Handling           |
| Matplotlib | Data Visualization            |
| Plotly     | Interactive Charts            |
| Groq API   | AI-Powered Financial Insights |

---

## 📁 Project Structure

```text
AI-Finance-Tracker/
│
├── app.py
├── requirements.txt
├── README.md
│
├── data/
│   ├── sample_finance.csv
│   └── sample_finance.xlsx
│
├── assets/
│   └── screenshots
│
└── utils/
    ├── data_processor.py
    ├── visualizer.py
    └── ai_assistant.py
```

---

## ⚙️ Installation

### Clone Repository

```bash
git clone https://github.com/yourusername/AI-Finance-Tracker.git
cd AI-Finance-Tracker
```

### Create Virtual Environment

```bash
python -m venv venv
```

### Activate Environment

#### Windows

```bash
venv\Scripts\activate
```

#### Mac/Linux

```bash
source venv/bin/activate
```

### Install Dependencies

```bash
pip install -r requirements.txt
```

---

## 🔑 Groq API Setup

Create a free API key from:

https://console.groq.com

Set your API key as an environment variable.

### Windows

```bash
set GROQ_API_KEY=your_api_key_here
```

### Mac/Linux

```bash
export GROQ_API_KEY=your_api_key_here
```

---

## ▶️ Run the Application

```bash
streamlit run app.py
```

The application will launch in your browser:

```text
http://localhost:8501
```

---

## 📊 Supported File Formats

| Format | Supported    |
| ------ | ------------ |
| CSV    | ✅            |
| XLSX   | ✅            |
| XLS    | ✅ (Optional) |

---

## 🤖 Example AI Queries

```text
Analyze my spending pattern.

What are my highest expenses?

Give me a financial summary.

Suggest ways to save more money.

Which category consumes most of my budget?

Find unusual transactions.
```

---

## 📸 Screenshots

### Dashboard

(Add screenshot here)

### Expense Analysis

(Add screenshot here)

### AI Financial Assistant

(Add screenshot here)

---

## 🔮 Future Enhancements

* Budget Planning
* Expense Forecasting
* Financial Goal Tracking
* AI Investment Suggestions
* PDF Report Generation
* Email Reports
* Multi-user Authentication
* Database Integration
* Voice-Based Finance Assistant

---

## 🤝 Contributing

Contributions are welcome!

1. Fork the repository
2. Create a new feature branch
3. Commit your changes
4. Push to your branch
5. Open a Pull Request

---

## 📝 License

This project is licensed under the MIT License.

---

## 👨‍💻 Author

**Akshay Taneja**

AI Consultant | Generative AI Trainer | Python Developer

If you found this project useful, don't forget to ⭐ the repository.
