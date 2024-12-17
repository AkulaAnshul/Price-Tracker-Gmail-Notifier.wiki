# Welcome to the Price-Tracker-Gmail-Notifier wiki!
## How to Use:
### 1. Clone the Repository
Clone this repository to your local machine:

bash
Copy code
git clone https://github.com/yourusername/Price-Tracker-Gmail-Notifier.git
cd Price-Tracker-Gmail-Notifier
### 2. Configure Email Settings
Email and Password: Replace the mail_user and mail_pass variables in the script with your Gmail credentials (or use an App Password if you have two-factor authentication enabled).
Make sure your Gmail account allows "Less Secure Apps" or use OAuth2 for Gmail (as described in the Google Documentation).
### 3. Set the URL and Target Price
In the script, modify the following variables to reflect the product URL and the price you want to track:

python
Copy code
url = "https://www.amazon.in/product-link"
target_cost = 6000  # Set the target price threshold
### 4. Run the Script
Run the script to start tracking the product price:

bash
Copy code
python track_price.py
The script will check the price of the product at regular intervals and send an email when the price falls below the target.

## How it Works:
The script fetches the webpage of the specified product using requests.
It uses BeautifulSoup to parse the HTML and extract the price.
It checks if the current price is below the target price, and if so, sends an email notification via Gmail using smtplib.
The script runs in an infinite loop and checks the price every hour (configurable).
## Customization:
Check Interval: The script checks the price at regular intervals (default: every hour). You can change this by modifying the check_interval parameter in the track_price function:

python
Copy code
check_interval = 3600  # 1 hour in seconds
Target Price: You can adjust the target_cost to whatever price you want to track.
### Contact:
For any issues, please open an issue on the GitHub repository or contact me at: akulaanshulrao@gmail.com.