import random
import string

# Our database to store links
database = {}

def generate_short_code():
    # Generate 6 random letters + numbers
    chars = string.ascii_letters + string.digits
    code = ''.join(random.choice(chars) for _ in range(6))
    return code

def shorten_url(long_url):
    code = generate_short_code()
    short_url = f"https://smd.ly/{code}"
    database[code] = long_url
    return short_url

def expand_url(short_url):
    code = short_url.split("/")[-1]
    return database.get(code, "Link not found!")

# --- MAIN PROGRAM ---
print("=== SMD URL SHORTENER ===")
print("1. Shorten URL")
print("2. Expand URL")

choice = input("Choose 1 or 2: ")

if choice == "1":
    long_url = input("Paste your long URL: ")
    short = shorten_url(long_url)
    print(f"\nYour short link is: {short}")
    print(f"Original: {long_url}")

elif choice == "2":
    short = input("Paste your short URL: ")
    original = expand_url(short)
    print(f"\nOriginal URL is: {original}")

else:
    print("Invalid choice!")
