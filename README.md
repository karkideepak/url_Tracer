🔗 URL Tracer
A Python script that traces the full redirect path of a given URL, showing each intermediate URL and its HTTP status code. Useful for debugging, SEO analysis, or understanding how links behave across the web.

📌 Features
Accepts a URL from the user
Follows all redirects using HTTP headers
Displays each intermediate URL and its status code
Sanitizes URLs for safe and readable output
Handles errors gracefully
🚀 How It Works
User Input
Prompts the user to enter a URL. Validates the format.

Redirect Tracing
Uses requests.Session() to follow redirects and capture each step in the chain.

Sanitization
Cleans and formats URLs using urllib.parse for safe display.

Output
Prints a list of all URLs in the redirect chain along with their HTTP status codes.

🧪 Example Output

🛠️ Requirements
Python 3.x
requests library
Install dependencies:


📈 Optional Enhancements
Export results to CSV or JSON
Add CLI support with argparse
Include response headers or timing info
Add timeout and retry logic
📂 File Structure
url_tracer/
│
├── tracer.py          # Main script
├── README.md          # Project documentation
└── requirements.txt   # Dependencies
📜 License
This project is licensed under the MIT License.
