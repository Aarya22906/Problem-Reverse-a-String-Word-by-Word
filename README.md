# Problem-Reverse-a-String-Word-by-Word
Given a string s consisting of words separated by spaces, reverse the order of words. Remove leading/trailing spaces and reduce multiple spaces to a single space.
def reverseWords(s: str) -> str:
    words = s.strip().split()
    words.reverse()
    return " ".join(words)
s = "the sky is blue"
print(reverseWords(s)) 
