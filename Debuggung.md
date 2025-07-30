# 🔍 Quick Guide: Debugging with `lldb`

## 🧭 Launch an App
```bash
lldb /path/to/your/app
run
```

## 📍 Set a Breakpoint
```bash
breakpoint set --name functionName
# or
breakpoint set --file MyClass.cpp --line 42
```

## ▶️ Run or Continue Execution
```bash
run          # Start the app
continue     # Resume after breakpoint
```

## 📌 Inspect Values
```bash
frame variable             # Show local variables
print myVar                # Print value of variable
expression myVar = 42      # Modify value
```

## 🐛 Backtrace and Step
```bash
bt              # Backtrace (stack)
step            # Step into
next            # Step over
finish          # Step out
```

## 💥 Quit
```bash
quit
```
