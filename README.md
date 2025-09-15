import random

choices = ["rock", "paper", "scissors"]

print("चलिए 'रॉक, पेपर, सिज़र्स' खेलते हैं!")

while True:
    # कंप्यूटर का विकल्प चुनें
    computer_choice = random.choice(choices)

    # खिलाड़ी से इनपुट लें
    user_choice = input("अपनी पसंद चुनें (rock, paper, scissors) या 'exit' दबाएं: ").lower()

    if user_choice == "exit":
        print("गेम खेलने के लिए धन्यवाद! अलविदा।")
        break

    if user_choice not in choices:
        print("यह एक मान्य विकल्प नहीं है। कृपया 'rock', 'paper' या 'scissors' में से चुनें।")
        continue # लूप को फिर से शुरू करें

    print(f"आपकी पसंद: {user_choice}")
    print(f"कंप्यूटर की पसंद: {computer_choice}")

    # परिणामों की जांच करें
    if user_choice == computer_choice:
        print("यह एक टाई है!")
    elif (user_choice == "rock" and computer_choice == "scissors") or \
         (user_choice == "scissors" and computer_choice == "paper") or \
         (user_choice == "paper" and computer_choice == "rock"):
        print("आप जीत गए!")
    else:
        print("आप हार गए।")

    print("---------------------------------")
    
    # New-project
