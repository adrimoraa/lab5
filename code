import re

with open("task1_en.txt", "r", encoding="utf-8") as file:
    text = file.read()

# Words  "c"
words_start_c = re.findall(r"\b[cC]\w*", text)

# "and" or "the"
words_after_and_the = re.findall(r"\b(?:and|the)\s+(\w+)", text, re.IGNORECASE)

print("Words starting with 'c':")
print(words_start_c)

print("\nWords after 'and' or 'the':")
print(words_after_and_the)


# 2

with open("task2.html", "r", encoding="utf-8") as file:
    html = file.read()

# fonts
fonts = re.findall(r"font-family:\s*([^;\"']+)", html)

fonts = list(set(fonts))  # remove duplicates

print("\nFont names:")
for font in fonts:
    print(font)

#3

import csv

with open("task3.txt", "r", encoding="utf-8") as file:
    data = file.read()

ids = re.findall(r"\b\d+\b", data)
last_names = re.findall(r"\b[A-Z][a-z]+\b", data)
emails = re.findall(r"\b[\w.-]+@[\w.-]+\.\w+\b", data)
dates = re.findall(r"\b\d{2}\.\d{2}\.\d{4}\b", data)
sites = re.findall(r"https?://\S+", data)

rows = zip(ids, last_names, emails, dates, sites)

with open("result.csv", "w", newline="", encoding="utf-8") as csvfile:
    writer = csv.writer(csvfile)
    writer.writerow(["ID", "Last Name", "Email", "Registration Date", "Website"])
    writer.writerows(rows)

print("\nCSV file created: result.csv")
