# Part A: The Critical Distinction

## How have you used AI for coding so far?

i have used AI to write code , generate code and also vibe code , ive also used AI to debug code , improve my code for optimizations and writes test cases

## Do you usually try problems yourself first?
i always put in the effort at first so as to understand the problem better , then later on i resort to using AI if the fix is taking to long to complete

## Can you explain code you've submitted without AI's help?
yeah absolutely, i only use AI generated code i fully understand to avoid creating bugs later on.  i tend understand how my code works before i use them in my projects

## What would happen if AI was unavailable during an exam or job test?
i believe im able to work or come up with a solution in any of these scenarios , i can always look up documentations , blog posts and online forums for solutions


# 2.Identify your current pattern
## Learner B: uses AI as a learning amplifier
i see AI as a tool that helps to boost my productivity and helps in broadening knowledge on certain topics

# 3.Write a short paragraph describing where you are today and what type of learner you want to become.
I believe right now im at the point where i use AI as a daily driver , i dont totally rely on it but i do use it only when its necessary to save time and cost. Im a slow learning and AI has been really helpful in getting me upto speed and i see my self as one to will learn alot from using AI 

# Part B: The Wrong Way vs. The Right Way

### Pseudocode
FUNCTION checkPalindrome(num)
    SET original = num
    SET reversed = 0

    WHILE num > 0
        SET reversed = reversed * 10 + (num MOD 10)
        SET num = num DIV 10
    END WHILE

    IF original == reversed THEN
        PRINT "Palindrome"
    ELSE
        PRINT "Not a Palindrome"
    END IF
END FUNCTION




# Step 1 - Do it yourself

``` py
#function declaration
def check_palindrome(text_to_check):

    # store original text
    original_text= text_to_check

    # reverse string    
    reversed_text=text_to_check[::-1]
    
    # compare orginal text with reversed
    # return true or false
    if original_text == reversed_text:
        print('is palindrome')

        return True
    else:
        print('not palindrome')
        return False

#function call
check_palindrome('racecar')
```
0(n)

# Step 2 - Use AI to learn
``` py
def check_palindrome(text_to_check):
    # 1. Clean the text: keep only letters/numbers and make lowercase
    cleaned = "".join(char.lower() for char in text_to_check if char.isalnum())
    
    # 2. Compare using slicing (fastest in Python)
    return cleaned == cleaned[::-1]

#This will now return True
print(check_palindrome('racecar'))
```


# Step 3 - Reflection
## What did you learn from solving it before asking AI?

i learnt they are cleaner and more efficient ways to write the code , also they are some edge cases my original implementation didnt cover

## How is your understanding different now?
it did improve , i made a mistake in my orginal code and the AI was able to pinpoint where the mistake was

## Could you now write similar functions (e.g., reverse a string) without help?
Yes, im confident i can write something similar without the help of AI


# Part C: Testing Your Understanding

## my attempt
``` py
def check_palindrome(text_to_check):
    # Step 1: Normalize the text (remove spaces/punctuation and lowercase it)
    # We do this first so we aren't comparing 'A' to 'a' or skipping spaces manually
    character = []
    for char in text_to_check:
        if char.isalnum():
            character.append(char.lower())
    
    # Step 2: Set up our pointers
    left = 0
    right = len(character) - 1
    
    # Step 3: Loop until the pointers meet in the middle
    while left < right:
        if character[left] != character[right]:
            print("Not a palindrome")
            print(character.index(character[left]))
            return False
        
        # Move pointers closer together
        left += 1
        right -= 1
        
    print("Is a palindrome")
    return True

#Testing the phrase
check_palindrome('A man a plan a canal Panama')
```

## Then use AI strategically:

response :

```
import re

def check_palindrome(s: str) -> bool:
    cleaned = re.sub(r'[^a-z0-9]', '', s.casefold())
    left, right = 0, len(cleaned) - 1

    while left < right:
        if cleaned[left] != cleaned[right]:
            return False
        left += 1
        right -= 1

    return True
```


## Reflect on what AI added that you didn't consider initially.
The AI was able to generate a more efficient code , the new code is ways more optimized uses less computed time and memory compared to my code , it also handled more edge cases like empty strings , numbers , special characters and empty spaces. It showed me there is always a better way to improve my code and i only needed to do more research 


# Part D: The Fairness Contract

*** The Fairness Contract ***

I will use AI when:

   I will use when I have attempted the problem by myself first, want other or efficient ways to fix a problem and also when I want to understand how something works

I will NOT use AI when:

    I am still learning fundamental concept, or havn't tried a problem i have encountered by myself first and neither will i attempt to or use it during an assesment or examination.

I know I'm using AI fairly when:

    I can explain my code without AI's help and be able to solve problems i encounter independently if it is similar to what i have done before.

        
Signed: Idi Mohammed Mohammed – 2026-02-16



# Interview: You're asked to explain a caching system design. What happens if you've always relied on AI to design systems?

ill explain the basic system design by head i learnt from using AI over the years


# Production Bug: At 2 AM, you must debug code generated by AI months ago - but AI is offline. Can you fix it?

honestly i would try to debug the problem , ill lookup documentations, online forums like stackoverflow , reach out to colleagues to help if im unable to come up with a fix

# New Technology: A new library is released, and AI hasn't been trained on it yet. How do you learn it?

i think my go to solution would be to go through the library documentations or watch tutorial videos on it

# Reflection: Write one paragraph explaining how using AI fairly today prepares you for real-world challenges like these.

Ive been using AI fairly i believe its a tool to boost productivity and guide a user during a project.


# Part E: Real-World Scenario Analysis

## Interview: You're asked to explain a caching system design. What happens if you've always relied on AI to design systems?

ill explain the basic system design by head i learnt from using AI over the years


## Production Bug: At 2 AM, you must debug code generated by AI months ago - but AI is offline. Can you fix it?

honestly i would try to debug the problem , ill lookup documentations, online forums like stackoverflow , reach out to colleagues to help if im unable to come up with a fix

## New Technology: A new library is released, and AI hasn't been trained on it yet. How do you learn it?

i think my go to solution would be to go through the library documentations or watch tutorial videos on it

## Reflection: Write one paragraph explaining how using AI fairly today prepares you for real-world challenges like these.

Ive been using AI fairly i believe its a tool to boost productivity and guide a user during a project.



# Part F: Building Irreplaceable Skills

# Exercise 5: Building Irreplaceable Skills

| Skill                    | Description                               | Rating | Improvement Plan |
|--------------------------|-------------------------------------------|--------|------------------|
| Problem Decomposition    | Breaking down problems logically          | 3/5    |Breaking big problems into smaller ones|
| Systems Thinking         | Understanding how components interact     | 3/5    |Ill start by making small projects then improving on them|
| Critical Evaluation      | Knowing when code is wrong or inefficient | 2.5/5    |Ill always ask myself is this correct and optimal while working|
| Debugging Mindset        | Investigating unexpected behavior         | 2/5    |Ill always try to isolate the smallest failing part|
| Conceptual Understanding | Knowing WHY, not just HOW                 | 3/5    |Practice by building small projects from scratch|


my lowest rated skill is debugging mindset
# my 3 improvement plan is as follows
1. i will try to understand the role every part of the code plays.
2. try new ways to do everything.
3. always do 15 minute drill for every problem.



