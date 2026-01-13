# Syntax Analysis

> **Icarus Nova** | Parsing strategies and AST construction.

## Overview

Syntax analysis (parsing) is the second phase of compilation. It takes tokens from the lexer and builds an Abstract Syntax Tree (AST) that represents the program's structure.

## What is a Parser?

A **parser** reads tokens and builds a tree structure (AST) that represents the program's syntax according to the language's grammar.

**Input:** Token stream
```
[LET, IDENTIFIER("x"), EQUALS, NUMBER(10), SEMICOLON]
```

**Output:** AST
```
LetStatement
  name: "x"
  value: NumberLiteral(10)
```

## Grammar

### Context-Free Grammar

**Definition:** A grammar defines valid program structures.

**Components:**
- **Terminals**: Tokens (keywords, operators, literals)
- **Non-terminals**: Grammar rules (expressions, statements)
- **Productions**: Rules that define structure
- **Start Symbol**: Top-level rule

**Example Grammar:**
```
program := statement*

statement := let_statement | print_statement

let_statement := 'let' identifier '=' expression ';'

print_statement := 'print' expression ';'

expression := term (('+' | '-') term)*

term := factor (('*' | '/') factor)*

factor := number | identifier | '(' expression ')'
```

### Notation

**BNF (Backus-Naur Form):**
```
<expression> ::= <term> | <expression> '+' <term>
```

**EBNF (Extended BNF):**
```
expression := term ('+' term)*
```

## Parsing Strategies

### 1. Recursive Descent

**Approach:** Write recursive functions for each grammar rule.

**Advantages:**
- Easy to understand
- Good error messages
- Full control
- No external tools

**Disadvantages:**
- Manual implementation
- Left recursion issues
- More code

**Example:**
```java
public class RecursiveDescentParser {
    private Lexer lexer;
    private Token currentToken;
    
    public ASTNode parse() {
        currentToken = lexer.nextToken();
        return parseProgram();
    }
    
    private ProgramNode parseProgram() {
        List<StatementNode> statements = new ArrayList<>();
        while (currentToken.getType() != TokenType.EOF) {
            statements.add(parseStatement());
        }
        return new ProgramNode(statements);
    }
    
    private StatementNode parseStatement() {
        if (currentToken.getType() == TokenType.LET) {
            return parseLetStatement();
        } else if (currentToken.getType() == TokenType.PRINT) {
            return parsePrintStatement();
        }
        throw new ParseException("Unexpected token");
    }
    
    private ExpressionNode parseExpression() {
        ExpressionNode left = parseTerm();
        while (currentToken.getType() == TokenType.PLUS ||
               currentToken.getType() == TokenType.MINUS) {
            Token op = currentToken;
            advance();
            ExpressionNode right = parseTerm();
            left = new BinaryExpressionNode(left, op, right);
        }
        return left;
    }
    
    private void advance() {
        currentToken = lexer.nextToken();
    }
}
```

### 2. LL(1) Parsing

**Approach:** Left-to-right, Leftmost derivation, 1 token lookahead.

**Characteristics:**
- Predictive parsing
- Table-driven
- Top-down

**Advantages:**
- Efficient
- Systematic
- Good for simple grammars

**Disadvantages:**
- Limited grammar support
- Left recursion issues
- Requires grammar transformation

### 3. LR Parsing

**Approach:** Left-to-right, Rightmost derivation.

**Variants:**
- **LR(0)**: No lookahead
- **SLR(1)**: Simple LR with 1 lookahead
- **LR(1)**: Full LR with 1 lookahead
- **LALR(1)**: Look-Ahead LR

**Advantages:**
- Handles more grammars
- Efficient
- Table-driven

**Disadvantages:**
- Complex implementation
- Large tables
- Harder to debug

### 4. Parser Generators

**Tools:**
- **ANTLR**: LL(*) parser generator
- **Yacc/Bison**: LALR parser generator
- **PEG**: Parser Expression Grammar

**Example (ANTLR):**
```antlr
grammar Mini;

program: statement*;

statement: let_statement | print_statement;

let_statement: 'let' IDENTIFIER '=' expression ';';

print_statement: 'print' expression ';';

expression: term (('+' | '-') term)*;

term: factor (('*' | '/') factor)*;

factor: NUMBER | IDENTIFIER | '(' expression ')';
```

## Abstract Syntax Tree (AST)

### What is an AST?

An **AST** is a tree representation of the program's structure, abstracting away syntax details.

**Example:**
```
Source: let x = 10 + 20;

AST:
LetStatement
  name: "x"
  value: BinaryExpression
    operator: +
    left: NumberLiteral(10)
    right: NumberLiteral(20)
```

### AST Node Types

**1. Program Node:**
```java
class ProgramNode {
    List<StatementNode> statements;
}
```

**2. Statement Nodes:**
```java
class LetStatementNode {
    String name;
    ExpressionNode value;
}

class PrintStatementNode {
    ExpressionNode value;
}
```

**3. Expression Nodes:**
```java
class BinaryExpressionNode {
    ExpressionNode left;
    Token operator;
    ExpressionNode right;
}

class NumberLiteralNode {
    Number value;
}

class IdentifierNode {
    String name;
}
```

### AST Design Principles

**1. Abstract Syntax:**
- Remove syntax sugar
- Focus on meaning
- Simplify structure

**2. Immutable:**
- Nodes don't change after creation
- Enables safe sharing
- Easier reasoning

**3. Typed:**
- Each node has a type
- Type information for semantic analysis
- Type safety

## Operator Precedence

### Problem

**Expression:** `1 + 2 * 3`

**Interpretations:**
- `(1 + 2) * 3 = 9` (wrong)
- `1 + (2 * 3) = 7` (correct)

### Solution: Precedence Rules

**Standard Precedence:**
1. Parentheses
2. Unary operators
3. Multiplication, Division
4. Addition, Subtraction
5. Comparison
6. Logical AND
7. Logical OR

### Implementation

**Approach 1: Grammar Levels**
```
expression := logical_or
logical_or := logical_and ('||' logical_and)*
logical_and := comparison ('&&' comparison)*
comparison := term (('==' | '!=' | '<' | '>') term)*
term := factor (('+' | '-') factor)*
factor := unary (('*' | '/') unary)*
unary := ('!' | '-') unary | primary
primary := number | identifier | '(' expression ')'
```

**Approach 2: Pratt Parsing**
```java
private ExpressionNode parseExpression(int precedence) {
    ExpressionNode left = parsePrefix();
    while (precedence < getPrecedence(currentToken)) {
        left = parseInfix(left, getPrecedence(currentToken));
    }
    return left;
}
```

## Error Handling

### Error Types

**1. Unexpected Token:**
```
Error: Expected ';' but found '}' at line 5, column 10
```

**2. Missing Token:**
```
Error: Missing ')' after expression at line 3, column 15
```

**3. Invalid Expression:**
```
Error: Invalid expression at line 2, column 8
```

### Error Recovery

**Strategies:**
1. **Panic Mode**: Skip until known delimiter
2. **Error Tokens**: Insert error token, continue
3. **Synchronization**: Skip to synchronization point
4. **Multiple Errors**: Report all errors

## Testing

### Test Cases

**Valid Programs:**
```java
@Test
void testLetStatement() {
    String source = "let x = 10;";
    Parser parser = new Parser(new Lexer(source));
    ASTNode ast = parser.parse();
    assertNotNull(ast);
    assertTrue(ast instanceof ProgramNode);
}
```

**Invalid Programs:**
```java
@Test
void testMissingSemicolon() {
    String source = "let x = 10";
    Parser parser = new Parser(new Lexer(source));
    assertThrows(ParseException.class, () -> parser.parse());
}
```

## Best Practices

### 1. Clear Grammar

- Use EBNF notation
- Document precedence
- Handle ambiguity

### 2. Good Error Messages

- Include location
- Show expected tokens
- Suggest fixes

### 3. Efficient Parsing

- Avoid backtracking when possible
- Cache results
- Optimize hot paths

### 4. Test Thoroughly

- Test all grammar rules
- Test edge cases
- Test error cases

## Next Steps

1. **AST Design**: [04-ast-design.md](./04-ast-design.md)
2. **Semantic Analysis**: [05-semantic-analysis.md](./05-semantic-analysis.md)

## Related Documents

- [AST Example](../examples/ast-example.md)
- [Parser AST Flow Diagram](../diagrams/parser-ast-flow.md)

---

**Last Updated:** 2026  
**Maintained by:** Icarus Nova Architecture Team  
**Version:** 1.0
