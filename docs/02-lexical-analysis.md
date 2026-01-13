# Lexical Analysis

> **Icarus Nova** | Building lexers and tokenizers.

## Overview

Lexical analysis is the first phase of compilation. It converts source code (a stream of characters) into tokens (meaningful units like keywords, identifiers, operators, and literals).

## What is a Lexer?

A **lexer** (also called a **tokenizer** or **scanner**) reads source code character by character and groups them into tokens.

**Input:** Character stream
```
let x = 10;
```

**Output:** Token stream
```
[LET, IDENTIFIER("x"), EQUALS, NUMBER(10), SEMICOLON]
```

## Token Types

### 1. Keywords

**Definition:** Reserved words with special meaning.

**Examples:**
- `if`, `else`, `while`, `for`
- `let`, `const`, `var`
- `function`, `return`
- `true`, `false`, `null`

**Design Considerations:**
- Reserved words vs. contextual keywords
- Case sensitivity
- Future-proofing (avoid common names)

### 2. Identifiers

**Definition:** Names for variables, functions, types.

**Rules:**
- Start with letter or underscore
- Followed by letters, digits, underscores
- Case sensitivity decision

**Examples:**
- `x`, `myVariable`, `_private`
- `calculateTotal`, `MAX_SIZE`

### 3. Literals

**Numbers:**
- Integers: `42`, `-10`
- Floats: `3.14`, `-0.5`
- Scientific: `1e10`, `2.5e-3`

**Strings:**
- Single quotes: `'hello'`
- Double quotes: `"world"`
- Escaping: `"say \"hello\""`

**Booleans:**
- `true`, `false`

**Null/None:**
- `null`, `nil`, `None`

### 4. Operators

**Arithmetic:**
- `+`, `-`, `*`, `/`, `%`

**Comparison:**
- `==`, `!=`, `<`, `>`, `<=`, `>=`

**Logical:**
- `&&`, `||`, `!`

**Assignment:**
- `=`, `+=`, `-=`, `*=`, `/=`

### 5. Punctuation

**Delimiters:**
- `(`, `)`, `{`, `}`, `[`, `]`
- `,`, `;`, `.`, `:`

## Building a Lexer

### Approach 1: Manual Implementation

**Steps:**
1. Read characters one by one
2. Identify token type
3. Build token value
4. Return token

**Example Structure:**
```java
public class Lexer {
    private String input;
    private int position;
    private int currentChar;
    
    public Lexer(String input) {
        this.input = input;
        this.position = 0;
        this.currentChar = input.length() > 0 ? input.charAt(0) : -1;
    }
    
    public Token nextToken() {
        skipWhitespace();
        
        if (currentChar == -1) {
            return new Token(TokenType.EOF, null);
        }
        
        if (Character.isLetter(currentChar)) {
            return readIdentifier();
        }
        
        if (Character.isDigit(currentChar)) {
            return readNumber();
        }
        
        if (currentChar == '"') {
            return readString();
        }
        
        return readOperator();
    }
    
    private Token readIdentifier() {
        StringBuilder sb = new StringBuilder();
        while (Character.isLetterOrDigit(currentChar)) {
            sb.append((char) currentChar);
            advance();
        }
        String value = sb.toString();
        TokenType type = isKeyword(value) ? TokenType.KEYWORD : TokenType.IDENTIFIER;
        return new Token(type, value);
    }
    
    private Token readNumber() {
        StringBuilder sb = new StringBuilder();
        while (Character.isDigit(currentChar)) {
            sb.append((char) currentChar);
            advance();
        }
        if (currentChar == '.') {
            sb.append('.');
            advance();
            while (Character.isDigit(currentChar)) {
                sb.append((char) currentChar);
                advance();
            }
        }
        return new Token(TokenType.NUMBER, sb.toString());
    }
    
    private void advance() {
        position++;
        if (position >= input.length()) {
            currentChar = -1;
        } else {
            currentChar = input.charAt(position);
        }
    }
}
```

### Approach 2: Regular Expressions

**Steps:**
1. Define token patterns as regex
2. Match patterns in order
3. Return matched token

**Example:**
```java
public class RegexLexer {
    private static final Pattern[] TOKEN_PATTERNS = {
        Pattern.compile("^\\d+(\\.\\d+)?"),           // Number
        Pattern.compile("^[a-zA-Z_][a-zA-Z0-9_]*"),   // Identifier
        Pattern.compile("^\"[^\"]*\""),               // String
        Pattern.compile("^\\+"),                       // Plus
        Pattern.compile("^-"),                         // Minus
        // ... more patterns
    };
    
    public Token nextToken(String input, int position) {
        String remaining = input.substring(position);
        for (Pattern pattern : TOKEN_PATTERNS) {
            Matcher matcher = pattern.matcher(remaining);
            if (matcher.find()) {
                String value = matcher.group();
                return new Token(getTokenType(pattern), value);
            }
        }
        throw new LexerException("Unexpected character");
    }
}
```

### Approach 3: Lexer Generators

**Tools:**
- **Lex/Flex**: C/C++ lexer generator
- **ANTLR**: Parser generator (includes lexer)
- **Ragel**: State machine compiler

**Example (ANTLR):**
```antlr
lexer grammar MiniLexer;

LET: 'let';
PRINT: 'print';
IDENTIFIER: [a-zA-Z_][a-zA-Z0-9_]*;
NUMBER: [0-9]+ ('.' [0-9]+)?;
PLUS: '+';
MINUS: '-';
EQUALS: '=';
SEMICOLON: ';';
WS: [ \t\r\n]+ -> skip;
```

## Common Challenges

### Challenge 1: Ambiguity

**Problem:** Same character sequence can be multiple tokens.

**Example:**
```
=  // Assignment or equality?
-  // Subtraction or unary minus?
```

**Solution:**
- Use longest match rule
- Context-dependent tokenization
- Lookahead

### Challenge 2: Whitespace

**Problem:** How to handle whitespace?

**Solutions:**
- Ignore (most languages)
- Significant (Python indentation)
- Tokenize separately

### Challenge 3: Comments

**Problem:** Comments should be ignored.

**Solutions:**
- Single-line: `// comment`
- Multi-line: `/* comment */`
- Nested comments handling

### Challenge 4: String Escaping

**Problem:** Strings contain special characters.

**Solutions:**
- Escape sequences: `\"`, `\n`, `\t`
- Raw strings: `r"no escaping"`
- Template strings: `` `value: ${x}` ``

## Error Handling

### Error Types

**1. Unexpected Character:**
```
Error: Unexpected character '@' at line 5, column 10
```

**2. Unterminated String:**
```
Error: Unterminated string at line 3, column 15
```

**3. Invalid Number:**
```
Error: Invalid number format at line 2, column 8
```

### Error Recovery

**Strategies:**
1. **Skip Character**: Skip invalid character and continue
2. **Skip Line**: Skip rest of line
3. **Panic Mode**: Skip until known delimiter
4. **Error Token**: Create error token, continue parsing

## Testing

### Test Cases

**Valid Tokens:**
```java
@Test
void testIdentifier() {
    Lexer lexer = new Lexer("x");
    Token token = lexer.nextToken();
    assertEquals(TokenType.IDENTIFIER, token.getType());
    assertEquals("x", token.getValue());
}

@Test
void testNumber() {
    Lexer lexer = new Lexer("42");
    Token token = lexer.nextToken();
    assertEquals(TokenType.NUMBER, token.getType());
    assertEquals("42", token.getValue());
}
```

**Error Cases:**
```java
@Test
void testUnexpectedCharacter() {
    Lexer lexer = new Lexer("@");
    assertThrows(LexerException.class, () -> lexer.nextToken());
}
```

## Best Practices

### 1. Clear Token Types

**Good:**
```java
enum TokenType {
    KEYWORD, IDENTIFIER, NUMBER, STRING,
    PLUS, MINUS, EQUALS, SEMICOLON
}
```

**Bad:**
```java
enum TokenType {
    TOKEN1, TOKEN2, TOKEN3  // Unclear
}
```

### 2. Efficient Implementation

- Use string builders for token values
- Avoid unnecessary copying
- Cache common tokens

### 3. Good Error Messages

- Include line and column numbers
- Show context
- Suggest fixes

### 4. Test Thoroughly

- Test all token types
- Test edge cases
- Test error cases
- Test performance

## Next Steps

1. **Syntax Analysis**: [03-syntax-analysis.md](./03-syntax-analysis.md)
2. **AST Design**: [04-ast-design.md](./04-ast-design.md)

## Related Documents

- [Tokens Example](../examples/tokens-example.md)
- [Lexer Flow Diagram](../diagrams/lexer-flow.md)

---

**Last Updated:** 2026  
**Maintained by:** Icarus Nova Architecture Team  
**Version:** 1.0
