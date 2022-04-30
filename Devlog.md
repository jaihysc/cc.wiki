# Devlog

## Parse tree | April 30

The parser is now capable of generating a parse tree for a small subset of the language. The parser will walk this parse tree in order to generate intermediate code.

Input:

```c
int main(int argc, char** argv) {
    return argc;
}
```

Parse tree:

```
root
└ function_definition
  ├ declaration_specifiers
  | └ type_specifier
  |   └ "int"
  ├ declarator
  | └ direct_declarator
  |   ├ identifier
  |   | └ "main"
  |   └ direct_declarator
  |     └ parameter_type_list
  |       └ parameter_list
  |         ├ parameter_declaration
  |         | ├ declaration_specifiers
  |         | | └ type_specifier
  |         | |   └ "int"
  |         | └ declarator
  |         |   └ direct_declarator
  |         |     └ identifier
  |         |       └ "argc"
  |         └ parameter_list
  |           └ parameter_declaration
  |             ├ declaration_specifiers
  |             | └ type_specifier
  |             |   └ "char"
  |             └ declarator
  |               ├ pointer
  |               | ├ "*"
  |               | └ pointer
  |               |   └ "*"
  |               └ direct_declarator
  |                 └ identifier
  |                   └ "argv"
  └ compound_statement
    └ block_item_list
      └ block_item
        └ statement
          └ jump_statement
            └ expression
              └ assignment_expression
                └ conditional_expression
                  └ logical_or_expression
                    └ logical_and_expression
                      └ inclusive_or_expression
                        └ exclusive_or_expression
                          └ and_expression
                            └ equality_expression
                              └ relational_expression
                                └ shift_expression
                                  └ additive_expression
                                    └ multiplicative_expression
                                      └ cast_expression
                                        └ unary_expression
                                          └ postfix_expression
                                            └ primary_expression
                                              └ identifier
                                                └ "argc"
```