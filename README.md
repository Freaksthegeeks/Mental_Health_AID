# Mental Health Aid

Lightweight Flask web app that evaluates simple questionnaire inputs and returns a recommended action (Self-Care, Guided Counseling, Regular Therapy, or Emergency Support).

## Architecture (flow)

```mermaid
flowchart LR
	User[User] -->|Open form| Index["index.html"]
	Index -->|Submit| App{"Flask /predict"}
	App -->|Load model| Model["mental_health_model.pkl"]
	Model -->|Predict| Result["result.html"]
	App -->|Append| Feedback["feedback.txt"]
	Train["train_model.py"] -->|Creates| Model
	App -->|Optional export| PDFKit["wkhtmltopdf / pdfkit"]
```

## Repository structure

- [app.py](app.py) - Flask web app handling routes, prediction, and feedback.
- [train_model.py](train_model.py) - Small script to train and export a Decision Tree model to `mental_health_model.pkl`.
- [requirements.txt](requirements.txt) - Python dependencies.
- [requirement.tx](requirement.tx) - user-provided copy of requirements.
- [templates/](templates/) - HTML templates: `index.html`, `result.html`, `thankyou.html`, `error.html`.
- [feedback.txt](feedback.txt) - Stores feedback submitted via the web form.

## Prerequisites

- Python 3.8 or newer
- pip
- (Optional) `wkhtmltopdf` for PDF generation used by `pdfkit` on Windows: https://wkhtmltopdf.org/downloads.html

## Installation

Create and activate a virtual environment and install dependencies:

```powershell
python -m venv .venv
.\\.venv\\Scripts\\Activate.ps1
pip install -r requirements.txt
```

## Train the model (optional)

To (re)create the model file used by the app:

```powershell
python train_model.py
```

This will display the trained decision tree and write `mental_health_model.pkl` to the project root.

## Run the application

```powershell
python app.py
```

Then open `http://localhost:5000` in your browser.

## Security & notes

- The app uses `pickle` to load a model—only load models from trusted sources.
- If you do not need PDF export, remove `pdfkit` and the `wkhtmltopdf` dependency.

## Want help?

If you'd like me to pin dependency versions in `requirements.txt`, add CI, or prepare a Dockerfile, tell me which you'd prefer next.
