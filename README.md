import random
import string
from colorama import init, Fore, Style

init(autoreset=True)

def generate_password(length=12):
    characters = string.ascii_letters + string.digits + string.punctuation
    password = ''.join(random.choice(characters) for _ in range(length))
    return password

def themed_output(password):
    print(Fore.CYAN + Style.BRIGHT + "\n[ŞifreBot] Yeni şifren hazır:")
    print(Fore.GREEN + Style.BRIGHT + f"🔐 {password}\n")
    print(Fore.YELLOW + "Güvenli bir yerde saklamayı unutma!")

# Kullanıcıdan uzunluk al
try:
    user_length = int(input(Fore.MAGENTA + "Kaç karakterlik şifre istiyorsun? (Örn: 12): "))
    if user_length < 6:
        print(Fore.RED + "⚠️ Şifre çok kısa! En az 6 karakter önerilir.")
    else:
        password = generate_password(user_length)
        themed_output(password)
except ValueError:
    print(Fore.RED + "Lütfen geçerli bir sayı gir.")
