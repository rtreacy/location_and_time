# Location and Time Data File Analyzer

This is a Spring AI application designed to recursively scan a directory structure and identify data files (CSV and TSV) that contain at least one **location** variable and at least one **time/date** variable.

The application uses **Ollama** with the **Llama 3.2** model to perform inference on both variable labels (headers) and sample data content to determine if a column represents a location or a temporal value.

## Features

-   **Recursive Directory Scanning**: Traverses multi-layer directory structures to find data files.
-   **CSV/TSV Support**: Automatically detects and parses Comma-Separated Values (`.csv`) and Tab-Separated Values (`.tab`, `.tab.csv`).
-   **LLM Inference**: Uses Spring AI and Ollama to intelligently classify columns based on context, rather than just simple keyword matching.
-   **Classification Criteria**:
    -   **Location**: Identifies cities, countries, coordinates (lat/lon), addresses, etc.
    -   **Time/Date**: Identifies years, months, timestamps, formatted dates, times, etc.

## Prerequisites

-   **Java 17** or higher.
-   **Maven** 3.6+.
-   **Ollama**: Installed and running locally.
-   **Llama 3.2 Model**: Pulled and available in Ollama.
    ```bash
    ollama pull llama3.2
    ```

## Configuration

The application can be configured via `src/main/resources/application.properties`:

```properties
# Base URL for Ollama API
spring.ai.ollama.base-url=http://localhost:11434

# LLM Model to use
spring.ai.ollama.chat.options.model=llama3.2:latest

# Root directory to start scanning (relative or absolute path)
analyzer.search-root=.
```

## How to Run

1.  Ensure Ollama is running and the `llama3.2` model is pulled.
2.  Clone the repository and navigate to the root directory.
3.  Run the application using Maven:

```bash
mvn spring-boot:run
```

## Project Structure

-   `src/main/java/com/example/analyzer/Application.java`: Main entry point.
-   `src/main/java/com/example/analyzer/AnalyzerService.java`: Core logic for directory traversal, CSV parsing, and LLM communication.
-   `data/`: Sample data directory with multi-layer CSV files for testing.

## Example Output

```text
Scanning directory: /Users/roberttreacy/location_and_time
Analyzing file: data/file1.csv
Found location variable: city
Found time/date variable: timestamp
RESULT: File file1.csv meets requirements (Has Location AND Time).

Analyzing file: data/subdir/file2.csv
RESULT: File file2.csv DOES NOT meet requirements.
 - Missing Location
 - Missing Time/Date

Analyzing file: data/subdir/file3.csv
Found location variable: lat
Found time/date variable: date
RESULT: File file3.csv meets requirements (Has Location AND Time).
```

## Dependencies

-   Spring Boot Starter
-   Spring AI (Ollama Starter)
-   Apache Commons CSV
-   Jackson Databind
