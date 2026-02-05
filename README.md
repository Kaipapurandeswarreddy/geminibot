# Gemini Bot

Gemini Bot is a small Flask web application that demonstrates how to integrate with Google's GenAI (Gemini) models to generate content from user input. It provides a simple web interface and backend that forwards prompts to a Gemini model and returns model responses.

## Features

- Web UI to enter prompts and view generated content
- Server-side integration with Google GenAI (Gemini) models
- Built with Flask and minimal dependencies for easy customization
- CORS support for frontend/back-end separation

## Demo

1. Start the app (see Usage below).
2. Open http://localhost:5000 in your browser.
3. Enter a prompt and submit to get a generated response from the Gemini model.

## Prerequisites

- Python 3.8+
- A Google Cloud service account (or API access) configured for GenAI access
- Network access to Google's GenAI API

## Configuration

Gemini access typically requires Google authentication. There are two common approaches:

1. Service account JSON (recommended for server apps)
   - Create a service account in Google Cloud with the required GenAI permissions.
   - Download the service account JSON key.
   - Set the environment variable:
     - `GOOGLE_APPLICATION_CREDENTIALS=/path/to/service-account.json`

2. API key (if your setup uses an API key)
   - Set an environment variable the app expects, for example:
     - `GENAI_API_KEY=your_api_key_here`
   - (Note: real GenAI access patterns may prefer service account credentials—refer to Google's GenAI docs for your account setup.)

Adjust the code in `main.py` to read the credential method you choose (e.g., via `os.environ`).

## Installation

1. Clone the repo:
   ```sh
   git clone https://github.com/Kaipapurandeswarreddy/geminibot.git
   cd geminibot
   ```

2. (Optional) Create and activate a virtual environment:
   ```sh
   python -m venv .venv
   source .venv/bin/activate  # macOS / Linux
   .venv\Scripts\activate     # Windows
   ```

3. Install dependencies:
   - If a `requirements.txt` exists:
     ```sh
     pip install -r requirements.txt
     ```
   - Otherwise:
     ```sh
     pip install flask google-genai flask-cors python-dotenv
     ```

## Usage

1. Ensure credentials are available (see Configuration).
2. Run the application:
   ```sh
   python main.py
   ```
   or, if using Flask launcher:
   ```sh
   export FLASK_APP=main.py
   flask run
   ```
3. Open your browser at: http://localhost:5000

The exact routes and UI depend on `main.py` — if you want, I can inspect that file and add route examples and sample API usage (curl) to this README.

## Development

- Edit `main.py` and frontend files to customize prompts, model selection, or UI.
- Add unit tests and linters to improve code quality.
- Use environment variables for all secrets—do not check keys into version control.

## Example (pseudo) backend usage

Below is a conceptual outline of how the app might call the GenAI model (adapt to the library/SDK you're using):

```py
from google_genai import Client

client = Client()
response = client.generate(model="gemini-2.5-flash", prompt="Hello world")
print(response.text)
```

Refer to Google GenAI SDK documentation for exact call signatures.

## Troubleshooting

- Authentication errors: verify `GOOGLE_APPLICATION_CREDENTIALS` path or API key and permissions.
- Network errors: confirm outbound network access to Google APIs from your host.
- Model errors: ensure the model name used is available to your project/account.

## Contributing

Contributions are welcome. Typical workflow:

1. Fork the repo
2. Create a topic branch
3. Make changes and add tests
4. Open a pull request describing your changes

Please include clear commit messages and a short description of behavior changes.

## License

This project is open source. Add a LICENSE file to specify the exact license (MIT, Apache-2.0, etc.). If you want, I can add an MIT license file for you.

## Acknowledgments

- Google GenAI / Gemini for the underlying model APIs
- Flask for the web framework

