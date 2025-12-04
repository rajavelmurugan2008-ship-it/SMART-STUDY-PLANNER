# SMART-STUDY-PLANNER
# Smart Study Planner
print("📚 SMART STUDY PLANNER\n")

# Number of subjects
n = int(input("How many subjects? "))

subjects = []
for i in range(n):
    name = input(f"Subject {i+1} Name: ")
    diff = int(input(f"Difficulty of {name} (1-Easy, 2-Medium, 3-Hard): "))
    subjects.append((name, diff))

hours = int(input("\nHow many hours can you study per day? "))

# Sort subjects by difficulty (Hard → Easy)
subjects.sort(key=lambda x: x[1], reverse=True)

print("\n🗓️ YOUR SMART TIMETABLE\n")

# Allocate time
time_per_subject = hours / n

for i, (name, difficulty) in enumerate(subjects):
    if difficulty == 3:
        extra = 0.5
    elif difficulty == 2:
        extra = 0.2
    else:
        extra = 0

    total = round(time_per_subject + extra, 1)
    print(f"{i+1}. {name:<12} → Study for {total} hours")

print("\n✨ Tip: Hard subjects are placed first for better focus.\n")
