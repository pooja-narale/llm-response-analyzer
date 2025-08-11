# LLM Comparison Tool

A Java console application that compares responses from OpenAI's GPT-3.5 and Anthropic's Claude for the same prompt.

## Prerequisites

- Java 17 or higher
- Maven 3.6 or higher
- API keys for both OpenAI and Anthropic

## Setup

1. **Clone the repository**
   ```bash
   git clone <repository-url>
   cd llm-comparison
   ```

2. **Set up environment variables**

   On Windows (Command Prompt):
   ```cmd
   setx OPENAI_API_KEY "your-openai-api-key"
   setx ANTHROPIC_API_KEY "your-anthropic-api-key"
   ```

   On Windows (PowerShell):
   ```powershell
   [System.Environment]::SetEnvironmentVariable('OPENAI_API_KEY','your-openai-api-key')
   [System.Environment]::SetEnvironmentVariable('ANTHROPIC_API_KEY','your-anthropic-api-key')
   ```

   On macOS/Linux:
   ```bash
   export OPENAI_API_KEY="your-openai-api-key"
   export ANTHROPIC_API_KEY="your-anthropic-api-key"
   ```

   **Note:** After setting the environment variables, you'll need to restart your terminal/IDE for the changes to take effect.

## Building the Application

```bash
mvn clean package
```

This will create two JAR files in the `target` directory:
- `llm-comparison-1.0-SNAPSHOT.jar`
- `llm-comparison-1.0-SNAPSHOT-jar-with-dependencies.jar`

## Running the Application

Run the application using the following command:

```bash
java -jar target/llm-comparison-1.0-SNAPSHOT-jar-with-dependencies.jar
```

## Output

The application will:
1. Print both model responses to the console with clear labels
2. Save a detailed comparison report to `comparison_report.md` in the project root directory

## Error Handling

The application will check for the presence of both API keys at startup and provide clear error messages if they're missing. It will also handle API request failures gracefully with appropriate error messages.

## Dependencies

- Jackson (for JSON processing)
- Java 17+ HTTP Client (included in Java 11+)

## License

This project is open source and available under the MIT License.
