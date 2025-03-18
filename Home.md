[icon]: https://raw.githubusercontent.com/inc0g-repoz/low-tier-script-engine/refs/heads/main/src/assets/icon.png

[//]: # (Colors: https://github.com/orgs/community/discussions/31570)
[//]: # (Blockquotes: [!NOTE] [!TIP] [!IMPORTANT] [!WARNING] [!CAUTION])

# ![icon] LTSE
This wiki gives you information on how to use LTSE inside your projects and how to write scripts in it's language.
> [!TIP]
> Before you test out the engine, take a look at the wiki pages. They are worth reading.<br>
> Make sure the feature you want to use is supported by the script language to avoid confusion.

### Syntax
The language used by LTSE is designed to look similar to C-like languages, which means any script in an abstract syntax tree before it's passed to the compiler by the engine looks somewhat like the pseudocode below.
```
// Root
operand operator operand; // chained expressions

// Inside a block followed by a control flow construct
construct (parameter) {
    operand operator operand; // chained expressions
}

// As a statement followed by a control flow construct
construct (parameter) operand operator operand; // chained expressions
```