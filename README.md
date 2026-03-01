# playwright-python-test

A testing framework built using Playwright and Python.

## Repository Structure

playwright-python-tests/
├── tests/
│   ├── test_todo_crud.py
│   └── __init__.py
├── pages/
│   └── todo_page.py  # Page Object Model for actions/assertions
├── utils/
│   └── helpers.py    # Custom fixtures, data
├── playwright.config.js
├── pytest.ini
├── requirements.txt
└── README.md

## Setup Instructions

Follow these steps to set up the project:

1. **Clone the repository**:
   ```bash
   git clone https://github.com/your-username/playwright-python-test.git
   cd playwright-python-test
   ```

2. **Create a virtual environment**:
   ```bash
   python -m venv venv
   ```

3. **Activate the virtual environment**:
   - On Windows:
     ```bash
     venv\Scripts\activate
     ```
   - On macOS/Linux:
     ```bash
     source venv/bin/activate
     ```

4. **Install dependencies**:
   ```bash
   pip install -r requirements.txt
   ```

5. **Install Playwright browsers**:
   ```bash
   playwright install
   ```

## Running Tests

To run the tests, use the following command:
```bash
pytest
```

## Additional Notes

- Ensure you have Python 3.7 or higher installed.
- For more information about Playwright, visit the [official documentation](https://playwright.dev/python/).
