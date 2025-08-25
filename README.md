def chatbot():
    print("Chatbot: Hello! I'm a basic chatbot. Type 'bye' to exit.")
    
    while True:
        user_input = input("You: ").lower()

        if user_input in ["hi", "hello"]:
            print("Chatbot: Hello there! How can I help you?")
        elif user_input in ["how are you", "how are you doing"]:
            print("Chatbot: I'm
