
# Currency Converter

![Java](https://img.shields.io/badge/Java-ED8B00?style=for-the-badge&logo=openjdk&logoColor=white)
![SQLite](https://img.shields.io/badge/SQLite-003B57?style=for-the-badge&logo=sqlite&logoColor=white)
![REST API](https://img.shields.io/badge/REST_API-009688?style=for-the-badge)
![Swing](https://img.shields.io/badge/Java_Swing-5382A1?style=for-the-badge)

## Project Overview

Currency Converter is a Java-based desktop application that allows users to convert amounts between different international currencies using exchange rates obtained from an external REST API.

The application provides a user-friendly graphical interface developed using Java Swing and AWT. It integrates ExchangeRate-API for currency conversion and uses SQLite to store and retrieve conversion history.

The project demonstrates Java programming, GUI development, REST API integration, multithreading, JSON processing and database connectivity using JDBC.

## Features

- Currency conversion using updated exchange rates.
- Support for multiple international currencies.
- Interactive graphical user interface using Java Swing.
- REST API integration using HTTP GET requests.
- JSON response parsing.
- Input validation and exception handling.
- Background API execution using SwingWorker.
- Persistent conversion history using SQLite.
- View previously performed currency conversions.
- Windows batch file for easy compilation and execution.

## Technologies Used

| Technology | Purpose |
|------------|---------|
| Java | Core application development |
| Java Swing | Graphical user interface |
| Java AWT | Layout management and event handling |
| SwingWorker | Background task execution |
| REST API | Currency conversion service |
| HttpURLConnection | HTTP communication |
| JSON | API response processing |
| JDBC | Database connectivity |
| SQLite | Conversion history storage |
| Git and GitHub | Version control |

## Project Structure

```text
Currency-Converter/
|
|-- lib/
|   |-- json-20231013.jar
|   |-- sqlite-jdbc-3.49.1.0.jar
|
|-- CurrencyConverterGUI.java
|-- CurrencyService.java
|-- DatabaseHandler.java
|-- ConversionRecord.java
|-- HistoryDialog.java
|-- currency_converter.db
|-- compile.bat
|-- .gitignore
|-- README.md
```

### File Description

| File | Description |
|------|-------------|
| CurrencyConverterGUI.java | Handles the GUI, user input and button events |
| CurrencyService.java | Sends HTTP requests and processes API responses |
| DatabaseHandler.java | Manages SQLite database operations |
| ConversionRecord.java | Represents individual conversion records |
| HistoryDialog.java | Displays previous conversion history |
| currency_converter.db | Stores conversion records |
| compile.bat | Compiles and launches the application |
| lib/ | Contains external JAR dependencies |
| .gitignore | Excludes unnecessary files from Git tracking |

## Application Workflow

1. The user enters an amount.
2. The user selects source and destination currencies.
3. Clicking the Convert button triggers an ActionListener.
4. The application receives and validates the input.
5. SwingWorker executes the conversion task in a background thread.
6. CurrencyService constructs the API endpoint.
7. An HTTP GET request is sent to ExchangeRate-API.
8. The API calculates the converted amount.
9. The application receives and parses the JSON response.
10. The converted amount is displayed in the GUI.
11. The conversion record is stored in the SQLite database.
12. Previous conversions can be accessed through the history feature.

## System Architecture

```mermaid
flowchart TD
    A[User Input] --> B[Java Swing GUI]
    B --> C[ActionListener]
    C --> D[Input Validation]
    D --> E[SwingWorker]
    E --> F[CurrencyService]
    F -->|HTTP GET Request| G[ExchangeRate API]
    G -->|JSON Response| F
    F --> H[Extract Converted Amount]
    H --> I[Display Result]
    I --> J[DatabaseHandler]
    J --> K[(SQLite Database)]
    K --> L[Conversion History]
```

## Currency Conversion Logic

The currency conversion is performed using the following mathematical formula:

Converted Amount = Input Amount x Exchange Rate

The application sends the source currency, destination currency and input amount to ExchangeRate-API. The API performs the calculation and returns the converted amount in JSON format.

### Example API Endpoint

```text
https://v6.exchangerate-api.com/v6/API_KEY/pair/USD/INR/100
```

### Example JSON Response

```json
{
    "result": "success",
    "base_code": "USD",
    "target_code": "INR",
    "conversion_rate": 85.0,
    "conversion_result": 8500.0
}
```

The exchange rate shown above is for demonstration purposes only.

## Database

SQLite is used to store currency conversion history locally.

The database stores information such as:

- Unique conversion ID
- Source currency
- Destination currency
- Original amount
- Converted amount
- Conversion date and time

JDBC and PreparedStatement are used to perform database operations.

The conversion history remains available even after closing and reopening the application.

## Prerequisites

Before running the application, ensure that the following requirements are met:

- Java JDK 17 or a compatible version.
- Windows operating system for batch file execution.
- Active internet connection.
- Valid ExchangeRate-API key.
- Required JAR libraries inside the lib folder.

No separate MySQL server, Maven or IDE installation is required.

## Installation and Setup

### Step 1: Clone the Repository

```bash
git clone https://github.com/charanaatukuri/Currency-Converter.git
```

### Step 2: Open the Project Directory

```bash
cd Currency-Converter
```

Alternatively, download the repository as a ZIP file and extract it.

### Step 3: Verify Java Installation

```bash
java -version
javac -version
```

### Step 4: Configure the API Key

Obtain an API key from:

https://www.exchangerate-api.com/

Configure the API key in CurrencyService.java according to the application's configuration.

Do not commit personal API keys to GitHub.

### Step 5: Run the Application

Double-click the compile.bat file or execute the following command in PowerShell:

```powershell
.\compile.bat
```

Alternatively, compile and run the application manually.

```bash
javac -cp ".;lib/*" *.java
```

```bash
java -cp ".;lib/*" CurrencyConverterGUI
```

## How to Use

1. Launch the Currency Converter application.
2. Select the source currency.
3. Select the destination currency.
4. Enter the amount to convert.
5. Click the Convert button.
6. View the converted amount.
7. Click the history button to view previous conversions.

## Future Enhancements

- Historical exchange rate visualization.
- Currency trend analysis.
- Export conversion history to CSV or PDF.
- Dark mode support.
- Offline conversion using cached exchange rates.
- Secure API key configuration.
- Standalone Windows executable application.

## Learning Outcomes

This project demonstrates practical knowledge of:

- Object-Oriented Programming
- Java Swing and AWT
- Event-driven programming
- Multithreading
- REST API integration
- HTTP request and response handling
- JSON processing
- JDBC and SQL
- Exception handling
- Git and GitHub version control

## Author

Developed as a Java desktop application project.

GitHub: [charanaatukuri](https://github.com/charanaatukuri)

---

If you find this project useful, consider giving the repository a star.
