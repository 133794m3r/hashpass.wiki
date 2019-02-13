1) Modify the warning function to check for substrings of the username or site name within the password, and also 
implement levenshtein distance in the future when comparing them for partial changes within the password to help with
the heuristics when guesstimating the password strength.

2) Move the warning text from the box beside the score to inside of the scorebar for the overall one-word guidance so that it works best on all browser types/sizes.