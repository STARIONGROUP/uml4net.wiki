# Reference properties

In order to translate a UML model to code we make use of the following conventions for reference properties, i.e. Associations and Composite Aggregation

## Associations

### A [0..1] --> [0..1] B

```
|- - - - - - - - - - - - - - - - - - - - - -|
|   _ _ _ _                      _ _ _ _    |
|  |       | [0..1]     [0..1]  |       |   |
|  |   A   |------------------->|   B   |   |
|  |_ _ _ _| prop_a     prop_b  |_ _ _ _|   |
|                                           |
|                                           |
|- - - - - - - - - - - - - - - - - - - - - -|

DTO:  A.prop_b
POCO: A.prop_b
SQL:  B.prop_a
```

#### DTO

```
public class A {
    public Guid? Prop_b {get; set;}
}

public class B {

}

```

#### POCO

```
public class A {
    public B? Prop_b {get; set;}
}

public class B {

}

```

#### SQL

```
TBD
```

### A [0..1] --> [1..1] B

```
|- - - - - - - - - - - - - - - - - - - - - -|
|                                           |
|   _ _ _ _                      _ _ _ _    |
|  |       | [0..1]     [1..1]  |       |   |
|  |   A   |------------------->|   B   |   |
|  |_ _ _ _| prop_a     prop_b  |_ _ _ _|   |
|                                           |
|                                           |
|- - - - - - - - - - - - - - - - - - - - - -|

DTO:  A.prop_b
POCO: A.prop_b
SQL:  A.prop_b -> Because of possibility of referential integrity check
```

#### DTO

```
public class A {
    public Guid Prop_b {get; set;}
}

public class B {

}
```

#### POCO

```
TBD
```

#### SQL

```
TBD
```

### A [0..1] --> [0..\*] B

```
|- - - - - - - - - - - - - - - - - - - - - -|
|                                           |
|   _ _ _ _                (>1)  _ _ _ _    |
|  |       | [0..1]     [0..\*]  |       |   |
|  |   A   |------------------->|   B   |   |
|  |_ _ _ _| prop_a     prop_b  |_ _ _ _|   |
|                                           |
|                                           |
|- - - - - - - - - - - - - - - - - - - - - -|

DTO:  A.prop_b
POCO: A.prop_b
SQL:  B.prop_a
```

#### DTO

```
TBD
```

#### POCO

```
TBD
```

#### SQL

```
TBD
```

### A [0..1] --> [1..\*] B

```
|- - - - - - - - - - - - - - - - - - - - - -|
|                                           |
|   _ _ _ _                (>1)  _ _ _ _    |
|  |       | [0..1]     [1..\*]  |       |   |
|  |   A   |---------- -------->|   B   |   |
|  |_ _ _ _| prop_a     prop_b  |_ _ _ _|   |
|                                           |
|                                           |
|- - - - - - - - - - - - - - - - - - - - - -|

DTO:  A.prop_b
POCO: A.prop_b
SQL:  B.prop_a
```

#### DTO

```
TBD
```

#### POCO

```
TBD
```

#### SQL

```
TBD
```

### A [0..1] --> [n..\*] B

```
|- - - - - - - - - - - - - - - - - - - - - -|
|                                           |
|   _ _ _ _            (>1)(>1)  _ _ _ _    |
|  |       | [0..1]     [n..\*]  |       |   |
|  |   A   |---------- -------->|   B   |   |
|  |_ _ _ _| prop_a     prop_b  |_ _ _ _|   |
|                                           |
|                                           |
|- - - - - - - - - - - - - - - - - - - - - -|

DTO:  A.prop_b
POCO: A.prop_b
SQL:  B.prop_a
```

#### DTO

```
TBD
```

#### POCO

```
TBD
```

#### SQL

```
TBD
```

### A [1..1] --> [0..1] B

```
|- - - - - - - - - - - - - - - - - - - - - -|
|                                           |
|   _ _ _ _                      _ _ _ _    |
|  |       | [1..1]     [0..1]  |       |   |
|  |   A   |------------------->|   B   |   |
|  |_ _ _ _| prop_a     prop_b  |_ _ _ _|   |
|                                           |
|                                           |
|- - - - - - - - - - - - - - - - - - - - - -|

DTO:  A.prop_b
POCO: A.prop_b
SQL:  B.prop_a
```

#### DTO

```
TBD
```

#### POCO

```
TBD
```

#### SQL

```
TBD
```

### A [1..1] --> [1..1] B

```
|- - - - - - - - - - - - - - - - - - - - - -|
|                                           |
|   _ _ _ _                      _ _ _ _    |
|  |       | [1..1]     [1..1]  |       |   |
|  |   A   |------------------->|   B   |   |
|  |_ _ _ _| prop_a     prop_b  |_ _ _ _|   |
|                                           |
|                                           |
|- - - - - - - - - - - - - - - - - - - - - -|

DTO:  A.prop_b
POCO: A.prop_b
SQL:  B.prop_a
```

#### DTO

```
TBD
```

#### POCO

```
TBD
```

#### SQL

```
TBD
```

### A [1..1] --> [0..\*] B

```
|- - - - - - - - - - - - - - - - - - - - - -|
|                                           |
|   _ _ _ _                (>1)  _ _ _ _    |
|  |       | [1..1]     [0..\*]  |       |   |
|  |   A   |------------------->|   B   |   |
|  |_ _ _ _| prop_a     prop_b  |_ _ _ _|   |
|                                           |
|                                           |
|- - - - - - - - - - - - - - - - - - - - - -|

DTO:  A.prop_b
POCO: A.prop_b
SQL:  B.prop_a
```

#### DTO

```
TBD
```

#### POCO

```
TBD
```

#### SQL

```
TBD
```

### A [1..1] --> [1..\*] B

```
|- - - - - - - - - - - - - - - - - - - - - -|
|                                           |
|   _ _ _ _                (>1)  _ _ _ _    |
|  |       | [1..1]     [1..\*]  |       |   |
|  |   A   |---------- -------->|   B   |   |
|  |_ _ _ _| prop_a     prop_b  |_ _ _ _|   |
|                                           |
|                                           |
|- - - - - - - - - - - - - - - - - - - - - -|

DTO:  A.prop_b
POCO: A.prop_b
SQL:  B.prop_a
```

#### DTO

```
TBD
```

#### POCO

```
TBD
```

#### SQL

```
TBD
```

### A [1..1] --> [n..\*] B

```
|- - - - - - - - - - - - - - - - - - - - - -|
|                                           |
|   _ _ _ _            (>1)(>1)  _ _ _ _    |
|  |       | [1..1]     [n..\*]  |       |   |
|  |   A   |---------- -------->|   B   |   |
|  |_ _ _ _| prop_a     prop_b  |_ _ _ _|   |
|                                           |
|                                           |
|- - - - - - - - - - - - - - - - - - - - - -|

DTO:  A.prop_b
POCO: A.prop_b
SQL:  B.prop_a
```

#### DTO

```
TBD
```

#### POCO

```
TBD
```

#### SQL

```
TBD
```

### A [0..\*] --> [0..1] B

```
|- - - - - - - - - - - - - - - - - - - - - -|
|                                           |
|   _ _ _ _                      _ _ _ _    |
|  |       | [0..\*]     [0..1]  |       |   |
|  |   A   |------------------->|   B   |   |
|  |_ _ _ _| prop_a     prop_b  |_ _ _ _|   |
|                                           |
|                                           |
|- - - - - - - - - - - - - - - - - - - - - -|

DTO:  A.prop_b
POCO: A.prop_b
SQL:  A.prop_b -> Because of cardinality switch
```

#### DTO

```
TBD
```

#### POCO

```
TBD
```

#### SQL

```
TBD
```

### A [0..\*] --> [1..1] B

```
|- - - - - - - - - - - - - - - - - - - - - -|
|                                           |
|   _ _ _ _                      _ _ _ _    |
|  |       | [0..\*]     [1..1]  |       |   |
|  |   A   |------------------->|   B   |   |
|  |_ _ _ _| prop_a     prop_b  |_ _ _ _|   |
|                                           |
|                                           |
|- - - - - - - - - - - - - - - - - - - - - -|

DTO:  A.prop_b
POCO: A.prop_b
SQL:  A.prop_b -> Because of cardinality switch
```

#### DTO

```
TBD
```

#### POCO

```
TBD
```

#### SQL

```
TBD
```

### A [0..\*] --> [0..\*] B

```
|- - - - - - - - - - - - - - - - - - - - - -|
|                                           |
|   _ _ _ _                (>1)  _ _ _ _    |
|  |       | [0..\*]     [0..\*]  |       |   |
|  |   A   |------------------->|   B   |   |
|  |_ _ _ _| prop_a     prop_b  |_ _ _ _|   |
|                                           |
|                                           |
|- - - - - - - - - - - - - - - - - - - - - -|

DTO:  A.prop_b
POCO: A.prop_b
SQL:  A.prop_a__B -> Junction Table
```

#### DTO

```
TBD
```

#### POCO

```
TBD
```

#### SQL

```
TBD
```

### A [0..\*] --> [1..\*] B

```
|- - - - - - - - - - - - - - - - - - - - - -|
|                                           |
|   _ _ _ _                (>1)  _ _ _ _    |
|  |       | [0..\*]     [1..\*]  |       |   |
|  |   A   |---------- -------->|   B   |   |
|  |_ _ _ _| prop_a     prop_b  |_ _ _ _|   |
|                                           |
|                                           |
|- - - - - - - - - - - - - - - - - - - - - -|

DTO:  A.prop_b
POCO: A.prop_b
SQL:  A.prop_a__B -> Junction Table
```

#### DTO

```
TBD
```

#### POCO

```
TBD
```

#### SQL

```
TBD
```

### A [0..\*] --> [n..\*] B

```
|- - - - - - - - - - - - - - - - - - - - - -|
|                                           |
|   _ _ _ _            (>1)(>1)  _ _ _ _    |
|  |       | [0..\*]     [n..\*]  |       |   |
|  |   A   |---------- -------->|   B   |   |
|  |_ _ _ _| prop_a     prop_b  |_ _ _ _|   |
|                                           |
|                                           |
|- - - - - - - - - - - - - - - - - - - - - -|

DTO:  A.prop_b
POCO: A.prop_b
SQL:  A.prop_a__B -> Junction Table
```

#### DTO

```
TBD
```

#### POCO

```
TBD
```

#### SQL

```
TBD
```

### A [1..\*] --> [0..1] B

```
|- - - - - - - - - - - - - - - - - - - - - -|
|                                           |
|   _ _ _ _                      _ _ _ _    |
|  |       | [1..\*]     [0..1]  |       |   |
|  |   A   |------------------->|   B   |   |
|  |_ _ _ _| prop_a     prop_b  |_ _ _ _|   |
|                                           |
|                                           |
|- - - - - - - - - - - - - - - - - - - - - -|

DTO:  A.prop_b
POCO: A.prop_b
SQL:  B.prop_a
```

#### DTO

```
TBD
```

#### POCO

```
TBD
```

#### SQL

```
TBD
```

### A [1..\*] --> [1..1] B

```
|- - - - - - - - - - - - - - - - - - - - - -|
|                                           |
|   _ _ _ _                      _ _ _ _    |
|  |       | [1..\*]     [1..1]  |       |   |
|  |   A   |------------------->|   B   |   |
|  |_ _ _ _| prop_a     prop_b  |_ _ _ _|   |
|                                           |
|                                           |
|- - - - - - - - - - - - - - - - - - - - - -|

DTO:  A.prop_b
POCO: A.prop_b
SQL:  B.prop_a
```

#### DTO

```
TBD
```

#### POCO

```
TBD
```

#### SQL

```
TBD
```

### A [1..\*] --> [0..\*] B

```
|- - - - - - - - - - - - - - - - - - - - - -|
|                                           |
|   _ _ _ _                (>1)  _ _ _ _    |
|  |       | [1..\*]     [0..\*]  |       |   |
|  |   A   |------------------->|   B   |   |
|  |_ _ _ _| prop_a     prop_b  |_ _ _ _|   |
|                                           |
|                                           |
|- - - - - - - - - - - - - - - - - - - - - -|

DTO:  A.prop_b
POCO: A.prop_b
SQL:  A_prop_a__B -> Many to Many table
```

#### DTO

```
TBD
```

#### POCO

```
TBD
```

#### SQL

```
TBD
```

### A [1..\*] --> [1..\*] B

```
|- - - - - - - - - - - - - - - - - - - - - -|
|                                           |
|   _ _ _ _                (>1)  _ _ _ _    |
|  |       | [1..\*]     [1..\*]  |       |   |
|  |   A   |---------- -------->|   B   |   |
|  |_ _ _ _| prop_a     prop_b  |_ _ _ _|   |
|                                           |
|                                           |
|- - - - - - - - - - - - - - - - - - - - - -|

DTO:  A.prop_b
POCO: A.prop_b
SQL:  A_prop_a__B -> Many to Many table
```

#### DTO

```
TBD
```

#### POCO

```
TBD
```

#### SQL

```
TBD
```

### A [1..\*] --> [n..\*] B

```
|- - - - - - - - - - - - - - - - - - - - - -|
|                                           |
|   _ _ _ _            (>1)(>1)  _ _ _ _    |
|  |       | [1..\*]     [n..\*]  |       |   |
|  |   A   |---------- -------->|   B   |   |
|  |_ _ _ _| prop_a     prop_b  |_ _ _ _|   |
|                                           |
|                                           |
|- - - - - - - - - - - - - - - - - - - - - -|

DTO:  A.prop_b
POCO: A.prop_b
SQL:  A_prop_a__B -> Many to Many table
```

#### DTO

```
TBD
```

#### POCO

```
TBD
```

#### SQL

```
TBD
```

### A [n..\*] --> [0..1] B

```
|- - - - - - - - - - - - - - - - - - - - - -|
|                                           |
|   _ _ _ _                      _ _ _ _    |
|  |       | [n..\*]     [0..1]  |       |   |
|  |   A   |------------------->|   B   |   |
|  |_ _ _ _| prop_a     prop_b  |_ _ _ _|   |
|                                           |
|                                           |
|- - - - - - - - - - - - - - - - - - - - - -|

DTO:  A.prop_b
POCO: A.prop_b
SQL:  A_prop_b -> because of single reference value on A side
```

#### DTO

```
TBD
```

#### POCO

```
TBD
```

#### SQL

```
TBD
```

### A [n..\*] --> [1..1] B

```
|- - - - - - - - - - - - - - - - - - - - - -|
|                                           |
|   _ _ _ _                      _ _ _ _    |
|  |       | [n..\*]     [1..1]  |       |   |
|  |   A   |------------------->|   B   |   |
|  |_ _ _ _| prop_a     prop_b  |_ _ _ _|   |
|                                           |
|                                           |
|- - - - - - - - - - - - - - - - - - - - - -|

DTO:  A.prop_b
POCO: A.prop_b
SQL:  A_prop_b -> because of single reference value on A side
```

#### DTO

```
TBD
```

#### POCO

```
TBD
```

#### SQL

```
TBD
```

### A [n..\*] --> [0..\*] B

```
|- - - - - - - - - - - - - - - - - - - - - -|
|                                           |
|   _ _ _ _                (>1)  _ _ _ _    |
|  |       | [n..\*]     [0..\*]  |       |   |
|  |   A   |------------------->|   B   |   |
|  |_ _ _ _| prop_a     prop_b  |_ _ _ _|   |
|                                           |
|                                           |
|- - - - - - - - - - - - - - - - - - - - - -|

DTO:  A.prop_b
POCO: A.prop_b
SQL:  A_prop_a__B -> Junction Table
```

#### DTO

```
TBD
```

#### POCO

```
TBD
```

#### SQL

```
TBD
```

### A [n..\*] --> [1..\*] B

```
|- - - - - - - - - - - - - - - - - - - - - -|
|                                           |
|   _ _ _ _                (>1)  _ _ _ _    |
|  |       | [n..\*]     [1..\*]  |       |   |
|  |   A   |---------- -------->|   B   |   |
|  |_ _ _ _| prop_a     prop_b  |_ _ _ _|   |
|                                           |
|                                           |
|- - - - - - - - - - - - - - - - - - - - - -|

DTO:  A.prop_b
POCO: A.prop_b
SQL:  A_prop_a__B -> Junction Table
```

#### DTO

```
TBD
```

#### POCO

```
TBD
```

#### SQL

```
TBD
```

### A [n..\*] --> [n..\*] B

```
|- - - - - - - - - - - - - - - - - - - - - -|
|                                           |
|   _ _ _ _            (>1)(>1)  _ _ _ _    |
|  |       | [n..\*]     [n..\*]  |       |   |
|  |   A   |---------- -------->|   B   |   |
|  |_ _ _ _| prop_a     prop_b  |_ _ _ _|   |
|                                           |
|                                           |
|- - - - - - - - - - - - - - - - - - - - - -|

DTO:  A.prop_b
POCO: A.prop_b
SQL:  A_prop_a__B -> Junction Table
```

#### DTO

```
TBD
```

#### POCO

```
TBD
```

#### SQL

```
TBD
```

## Composite Aggregration

> [!IMPORTANT]
> Please note that for composite aggregation on the `owner` side we only support [1..1] as other multiplicities are not supported in our
modelling strategy and code generation.

### A [1..1] --> [0..1] B

```
|- - - - - - - - - - - - - - - - - - - - - -|
|                                           |
|   _ _ _ _                      _ _ _ _    |
|  |       | [1..1]     [0..1]  |       |   |
|  |   A   |◆------------------>|   B   |   |
|  |_ _ _ _| prop_a     prop_b  |_ _ _ _|   |
|                                           |
|                                           |
|- - - - - - - - - - - - - - - - - - - - - -|

DTO:  A.prop_b
      B.Container
POCO: A.prop_b
      B.Container
SQL:  B.prop_a
```

#### DTO

```
TBD
```

#### POCO

```
TBD
```

#### SQL

```
TBD
```

### A [1..1] --> [1..1] B

```
|- - - - - - - - - - - - - - - - - - - - - -|
|                                           |
|   _ _ _ _                      _ _ _ _    |
|  |       | [1..1]     [1..1]  |       |   |
|  |   A   |◆------------------>|   B   |   |
|  |_ _ _ _| prop_a     prop_b  |_ _ _ _|   |
|                                           |
|                                           |
|- - - - - - - - - - - - - - - - - - - - - -|

DTO:  A.prop_b
      B.Container
POCO: A.prop_b
      B.Container
SQL:  B.prop_a
```

#### DTO

```
TBD
```

#### POCO

```
TBD
```

#### SQL

```
TBD
```

### A [1..1] --> [0..\*] B

```
|- - - - - - - - - - - - - - - - - - - - - -|
|                                           |
|   _ _ _ _                (>1)  _ _ _ _    |
|  |       | [1..1]     [0..\*]  |       |   |
|  |   A   |◆------------------>|   B   |   |
|  |_ _ _ _| prop_a     prop_b  |_ _ _ _|   |
|                                           |
|                                           |
|- - - - - - - - - - - - - - - - - - - - - -|

DTO:  A.prop_b
      B.Container
POCO: A.prop_b
      B.Container
SQL:  B.prop_a
```

#### DTO

```
TBD
```

#### POCO

```
TBD
```

#### SQL

```
TBD
```

### A [1..1] --> [1..\*] B

```
|- - - - - - - - - - - - - - - - - - - - - -|
|                                           |
|   _ _ _ _                (>1)  _ _ _ _    |
|  |       | [1..1]     [1..\*]  |       |   |
|  |   A   |◆--------- -------->|   B   |   |
|  |_ _ _ _| prop_a     prop_b  |_ _ _ _|   |
|                                           |
|                                           |
|- - - - - - - - - - - - - - - - - - - - - -|

DTO:  A.prop_b
      B.Container
POCO: A.prop_b
      B.Container
SQL:  B.prop_a
```

#### DTO

```
TBD
```

#### POCO

```
TBD
```

#### SQL

```
TBD
```

### A [1..1] --> [n..\*] B

```
|- - - - - - - - - - - - - - - - - - - - - -|
|                                           |
|   _ _ _ _            (>1)(>1)  _ _ _ _    |
|  |       | [1..1]     [n..\*]  |       |   |
|  |   A   |◆--------- -------->|   B   |   |
|  |_ _ _ _| prop_a     prop_b  |_ _ _ _|   |
|                                           |
|                                           |
|- - - - - - - - - - - - - - - - - - - - - -|

DTO:  A.prop_b
      B.Container
POCO: A.prop_b
      B.Container
SQL:  B.prop_a
```

#### DTO

```
TBD
```

#### POCO

```
TBD
```

#### SQL

```
TBD
```
