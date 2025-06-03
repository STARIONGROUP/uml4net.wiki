# Reference properties

In order to translate a UML model to code we make use of the following conventions for reference properties, i.e. Associations and Composite Aggregation. 
The assumption we make is that each class has a property that is it's unique identifier, the unique identifier is used as reference pointer for DTO and SQL foreign key constraint generation. We typically make use of Guid or UUID for the unique identifier. 

## Associations

### A [0..1] --> [0..1] B

```
   _ _ _ _                      _ _ _ _
  |       | [0..1]     [0..1]  |       |
  |   A   |------------------->|   B   |
  |_ _ _ _| prop_a     prop_b  |_ _ _ _|

DTO:  A.prop_b
POCO: A.prop_b
SQL:  B.prop_a Proposed change: use A.prop_b here
```

#### DTO

```
public class A {

    /// <summary>
    /// Gets or sets the (nullable) unique identifier of <see cref="B"/>
    /// </summary>
    public Guid? Prop_b { get; set; }
}

public class B {
    // B does not know of A
}

```

#### POCO

```
public class A {

    /// <summary>
    /// Gets or sets the (nullable) reference to <see cref="B"/>
    /// </summary>
    public B? Prop_b { get; set; }
}

public class B {
    // B does not know of A
}

```

#### SQL

```
CREATE TABLE "A" (
    id UUID PRIMARY KEY
)

CREATE TABLE "B" (
    id UUID PRIMARY KEY,
    a_id UUID
)

ALTER TABLE "B" ADD CONSTRAINT fk_a FOREIGN KEY (a_id) REFERENCES "A"("id") DEFERRABLE;
```

### A [0..1] --> [1..1] B

```
   _ _ _ _                      _ _ _ _ 
  |       | [0..1]     [1..1]  |       |
  |   A   |------------------->|   B   |
  |_ _ _ _| prop_a     prop_b  |_ _ _ _|

DTO:  A.prop_b
POCO: A.prop_b
SQL:  A.prop_b -> Because of possibility of referential integrity check
```

#### DTO

```
public class A {

    /// <summary>
    /// Gets or sets the unique identifier of <see cref="B"/>
    /// </summary>
    public Guid Prop_b { get; set; }
}

public class B {
    // B does not know of A
}
```

#### POCO

```
public class A {

    /// <summary>
    /// Gets or sets the reference to <see cref="B"/>
    /// </summary>
    public B Prop_b { get; set; }
}

public class B {
    // B does not know of A
}
```

#### SQL

```
CREATE TABLE "A" (
    id UUID PRIMARY KEY
    b_id UUID NOT NULL
)

CREATE TABLE "B" (
    id UUID PRIMARY KEY,
)

ALTER TABLE "A" ADD CONSTRAINT fk_b FOREIGN KEY (b_id) REFERENCES "B"("id") DEFERRABLE;
```

### A [0..1] --> [0..\*] B

```
   _ _ _ _                (>1)  _ _ _ _ 
  |       | [0..1]     [0..*]  |       |
  |   A   |------------------->|   B   |
  |_ _ _ _| prop_a     prop_b  |_ _ _ _|

DTO:  A.prop_b
POCO: A.prop_b
SQL:  B.prop_a
```

#### DTO

```
public class A {

    /// <summary>
    /// Gets or sets the unique identifiers of <see cref="B"/>
    /// </summary>
    public List<Guid> Prop_b { get; set; }
}

public class B {
    // B does not know of A
}
```

#### POCO

```
public class A {

    /// <summary>
    /// Gets or sets the list of reference to <see cref="B"/>
    /// </summary>
    public List<B> Prop_b { get; set; }
}

public class B {
    // B does not know of A
}
```

#### SQL

```
CREATE TABLE "A" (
    id UUID PRIMARY KEY
)

CREATE TABLE "B" (
    id UUID PRIMARY KEY,
    a_id UUID
)

ALTER TABLE "B" ADD CONSTRAINT fk_a FOREIGN KEY (a_id) REFERENCES "A"("id") DEFERRABLE;
```

### A [0..1] --> [1..\*] B

```
   _ _ _ _                (>1)  _ _ _ _ 
  |       | [0..1]     [1..*]  |       |
  |   A   |---------- -------->|   B   |
  |_ _ _ _| prop_a     prop_b  |_ _ _ _|

DTO:  A.prop_b
POCO: A.prop_b
SQL:  B.prop_a
```

#### DTO

```
public class A {

    /// <summary>
    /// Gets or sets the unique identifiers of <see cref="B"/>
    /// </summary>
    public List<Guid> Prop_b { get; set; }
}

public class B {
    // B does not know of A
}
```

#### POCO

```
public class A {

    /// <summary>
    /// Gets or sets the list of reference to <see cref="B"/>
    /// </summary>
    public List<B> Prop_b { get; set; }
}

public class B {
    // B does not know of A
}
```

#### SQL

```
CREATE TABLE "A" (
    id UUID PRIMARY KEY
)

CREATE TABLE "B" (
    id UUID PRIMARY KEY,
    a_id UUID
)

ALTER TABLE "B" ADD CONSTRAINT fk_a FOREIGN KEY (a_id) REFERENCES "A"("id") DEFERRABLE;
```

### A [0..1] --> [n..\*] B

```
   _ _ _ _            (>1)(>1)  _ _ _ _ 
  |       | [0..1]     [n..*]  |       |
  |   A   |---------- -------->|   B   |
  |_ _ _ _| prop_a     prop_b  |_ _ _ _|

DTO:  A.prop_b
POCO: A.prop_b
SQL:  B.prop_a
```

#### DTO

```
public class A {

    /// <summary>
    /// Gets or sets the unique identifiers of <see cref="B"/>
    /// </summary>
    public List<Guid> Prop_b { get; set; }
}

public class B {
    // B does not know of A
}
```

#### POCO

```
public class A {

    /// <summary>
    /// Gets or sets the list of reference to <see cref="B"/>
    /// </summary>
    public List<B> Prop_b { get; set; }
}

public class B {
    // B does not know of A
}
```

#### SQL

```
CREATE TABLE "A" (
    id UUID PRIMARY KEY
)

CREATE TABLE "B" (
    id UUID PRIMARY KEY,
    a_id UUID
)

ALTER TABLE "B" ADD CONSTRAINT fk_a FOREIGN KEY (a_id) REFERENCES "A"("id") DEFERRABLE;
```

### A [1..1] --> [0..1] B 

```
   _ _ _ _                      _ _ _ _ 
  |       | [1..1]     [0..1]  |       |
  |   A   |------------------->|   B   |
  |_ _ _ _| prop_a     prop_b  |_ _ _ _|

DTO:  A.prop_b
POCO: A.prop_b
SQL:  B.prop_a
```

#### DTO

```
public class A {

    /// <summary>
    /// Gets or sets the (nullable) unique identifier of <see cref="B"/>
    /// </summary>
    public Guid? Prop_b { get; set; }
}

public class B {
    // B does not know of A
}
```

#### POCO

```
public class A {

    /// <summary>
    /// Gets or sets the list of reference to <see cref="B"/>
    /// </summary>
    public B? Prop_b { get; set; }
}

public class B {
    // B does not know of A
}
```
#### SQL

```
CREATE TABLE "A" (
    id UUID PRIMARY KEY
)

CREATE TABLE "B" (
    id UUID PRIMARY KEY,
    a_id UUID NOT NULL
)

ALTER TABLE "B" ADD CONSTRAINT fk_a FOREIGN KEY (a_id) REFERENCES "A"("id") DEFERRABLE;
```

### A [1..1] --> [1..1] B

```
   _ _ _ _                      _ _ _ _ 
  |       | [1..1]     [1..1]  |       |
  |   A   |------------------->|   B   |
  |_ _ _ _| prop_a     prop_b  |_ _ _ _|

DTO:  A.prop_b
POCO: A.prop_b
SQL:  B.prop_a
```

#### DTO

```
public class A {

    /// <summary>
    /// Gets or sets the unique identifier of <see cref="B"/>
    /// </summary>
    public Guid Prop_b { get; set; }
}

public class B {
    // B does not know of A
}
```

#### POCO

```
public class A {

    /// <summary>
    /// Gets or sets the unique identifier of <see cref="B"/>
    /// </summary>
    public B Prop_b { get; set; }
}

public class B {
    // B does not know of A
}
```

#### SQL

```
CREATE TABLE "A" (
    id UUID PRIMARY KEY
)

CREATE TABLE "B" (
    id UUID PRIMARY KEY,
    a_id UUID NOT NULL
)

ALTER TABLE "B" ADD CONSTRAINT fk_a FOREIGN KEY (a_id) REFERENCES "A"("id") DEFERRABLE;
```

### A [1..1] --> [0..\*] B

```
   _ _ _ _                (>1)  _ _ _ _ 
  |       | [1..1]     [0..*]  |       |
  |   A   |------------------->|   B   |
  |_ _ _ _| prop_a     prop_b  |_ _ _ _|

DTO:  A.prop_b
POCO: A.prop_b
SQL:  B.prop_a
```

#### DTO

```
public class A {

    /// <summary>
    /// Gets or sets the unique identifiers of <see cref="B"/>
    /// </summary>
    public List<Guid> Prop_b { get; set; }
}

public class B {
    // B does not know of A
}
```

#### POCO

```
public class A {

    /// <summary>
    /// Gets or sets the unique identifiers of <see cref="B"/>
    /// </summary>
    public List<B> Prop_b { get; set; }
}

public class B {
    // B does not know of A
}
```

#### SQL

```
CREATE TABLE "A" (
    id UUID PRIMARY KEY
)

CREATE TABLE "B" (
    id UUID PRIMARY KEY,
    a_id UUID NOT NULL
)

ALTER TABLE "B" ADD CONSTRAINT fk_a FOREIGN KEY (a_id) REFERENCES "A"("id") DEFERRABLE;
```

### A [1..1] --> [1..\*] B

```
   _ _ _ _                (>1)  _ _ _ _ 
  |       | [1..1]     [1..*]  |       |
  |   A   |---------- -------->|   B   |
  |_ _ _ _| prop_a     prop_b  |_ _ _ _|

DTO:  A.prop_b
POCO: A.prop_b
SQL:  B.prop_a
```

#### DTO

```
public class A {

    /// <summary>
    /// Gets or sets the unique identifiers of <see cref="B"/>
    /// </summary>
    public List<Guid> Prop_b { get; set; }
}

public class B {
    // B does not know of A
}
```

#### POCO

```
public class A {

    /// <summary>
    /// Gets or sets the unique identifiers of <see cref="B"/>
    /// </summary>
    public List<Guid> Prop_b { get; set; }
}

public class B {
    // B does not know of A
}
```

#### SQL

```
CREATE TABLE "A" (
    id UUID PRIMARY KEY
)

CREATE TABLE "B" (
    id UUID PRIMARY KEY,
    a_id UUID NOT NULL
)

ALTER TABLE "B" ADD CONSTRAINT fk_a FOREIGN KEY (a_id) REFERENCES "A"("id") DEFERRABLE;
```

### A [1..1] --> [n..\*] B

```
   _ _ _ _            (>1)(>1)  _ _ _ _ 
  |       | [1..1]     [n..*]  |       |
  |   A   |---------- -------->|   B   |
  |_ _ _ _| prop_a     prop_b  |_ _ _ _|

DTO:  A.prop_b
POCO: A.prop_b
SQL:  B.prop_a
```

#### DTO

```
public class A {

    /// <summary>
    /// Gets or sets the unique identifiers of <see cref="B"/>
    /// </summary>
    public List<Guid> Prop_b { get; set; }
}

public class B {
    // B does not know of A
}
```

#### POCO

```
public class A {

    /// <summary>
    /// Gets or sets the unique identifiers of <see cref="B"/>
    /// </summary>
    public List<B> Prop_b { get; set; }
}

public class B {
    // B does not know of A
}
```

#### SQL

```
CREATE TABLE "A" (
    id UUID PRIMARY KEY
)

CREATE TABLE "B" (
    id UUID PRIMARY KEY,
    a_id UUID NOT NULL
)

ALTER TABLE "B" ADD CONSTRAINT fk_a FOREIGN KEY (a_id) REFERENCES "A"("id") DEFERRABLE;
```

### A [0..\*] --> [0..1] B

```
   _ _ _ _                      _ _ _ _ 
  |       | [0..*]     [0..1]  |       |
  |   A   |------------------->|   B   |
  |_ _ _ _| prop_a     prop_b  |_ _ _ _|

DTO:  A.prop_b
POCO: A.prop_b
SQL:  A.prop_b -> Because of cardinality switch
```

#### DTO

```
public class A {

    /// <summary>
    /// Gets or sets the unique identifiers of <see cref="B"/>
    /// </summary>
    public Guid? Prop_b { get; set; }
}

public class B {
    // B does not know of A
}
```

#### POCO

```
public class A {

    /// <summary>
    /// Gets or sets the unique identifiers of <see cref="B"/>
    /// </summary>
    public B? Prop_b { get; set; }
}

public class B {
    // B does not know of A
}
```

#### SQL

```
CREATE TABLE "A" (
    id UUID PRIMARY KEY,
    b_id UUID
)

CREATE TABLE "B" (
    id UUID PRIMARY KEY
)

ALTER TABLE "A" ADD CONSTRAINT fk_b FOREIGN KEY (b_id) REFERENCES "B"("id") DEFERRABLE;
```

### A [0..\*] --> [1..1] B

```
   _ _ _ _                      _ _ _ _ 
  |       | [0..*]     [1..1]  |       |
  |   A   |------------------->|   B   |
  |_ _ _ _| prop_a     prop_b  |_ _ _ _|

DTO:  A.prop_b
POCO: A.prop_b
SQL:  A.prop_b -> Because of cardinality switch
```

#### DTO

```
public class A {

    /// <summary>
    /// Gets or sets the unique identifiers of <see cref="B"/>
    /// </summary>
    public Guid Prop_b { get; set; }
}

public class B {
    // B does not know of A
}
```

#### POCO

```
public class A {

    /// <summary>
    /// Gets or sets the unique identifiers of <see cref="B"/>
    /// </summary>
    public B Prop_b { get; set; }
}

public class B {
    // B does not know of A
}
```

#### SQL

```
CREATE TABLE "A" (
    id UUID PRIMARY KEY,
    b_id UUID NOT NULL
)

CREATE TABLE "B" (
    id UUID PRIMARY KEY
)

ALTER TABLE "A" ADD CONSTRAINT fk_b FOREIGN KEY (b_id) REFERENCES "B"("id") DEFERRABLE;
```

### A [0..\*] --> [0..\*] B

```
   _ _ _ _                (>1)  _ _ _ _ 
  |       | [0..*]     [0..*]  |       |
  |   A   |------------------->|   B   |
  |_ _ _ _| prop_a     prop_b  |_ _ _ _|

DTO:  A.prop_b
POCO: A.prop_b
SQL:  A.prop_a__B -> Junction Table
```

#### DTO

```
public class A {

    /// <summary>
    /// Gets or sets the unique identifiers of <see cref="B"/>
    /// </summary>
    public List<Guid> Prop_b { get; set; }
}

public class B {
    // B does not know of A
}
```

#### POCO

```
public class A {

    /// <summary>
    /// Gets or sets the unique identifiers of <see cref="B"/>
    /// </summary>
    public List<Guid> Prop_b { get; set; }
}

public class B {
    // B does not know of A
}
```

#### SQL

```
CREATE TABLE "A" (
    id UUID PRIMARY KEY
)

CREATE TABLE "B" (
    id UUID PRIMARY KEY
)

CREATE TABLE "A_b_id__B"
(
    "sourceA" UUID NOT NULL,
    "targetB" UUID NOT NULL,
    PRIMARY KEY ("sourceA", "targetB")
)

ALTER TABLE "A_b_id__B" ADD CONSTRAINT "A_FK_Source" FOREIGN KEY ("sourceA") REFERENCES "A" ("id") ON UPDATE CASCADE ON DELETE CASCADE DEFERRABLE;
ALTER TABLE "A_b_id__B" ADD CONSTRAINT "B_FK_Target" FOREIGN KEY ("targetB") REFERENCES "B" ("id") ON UPDATE CASCADE ON DELETE CASCADE DEFERRABLE;
```

### A [0..\*] --> [1..\*] B

```
   _ _ _ _                (>1)  _ _ _ _ 
  |       | [0..*]     [1..*]  |       |
  |   A   |---------- -------->|   B   |
  |_ _ _ _| prop_a     prop_b  |_ _ _ _|

DTO:  A.prop_b
POCO: A.prop_b
SQL:  A.prop_a__B -> Junction Table
```

#### DTO

```
public class A {

    /// <summary>
    /// Gets or sets the unique identifiers of <see cref="B"/>
    /// </summary>
    public List<Guid> Prop_b { get; set; }
}

public class B {
    // B does not know of A
}
```

#### POCO

```
public class A {

    /// <summary>
    /// Gets or sets the unique identifiers of <see cref="B"/>
    /// </summary>
    public List<B> Prop_b { get; set; }
}

public class B {
    // B does not know of A
}
```

#### SQL

```
CREATE TABLE "A" (
    id UUID PRIMARY KEY
)

CREATE TABLE "B" (
    id UUID PRIMARY KEY
)

CREATE TABLE "A_b_id__B"
(
    "sourceA" UUID NOT NULL,
    "targetB" UUID NOT NULL,
    PRIMARY KEY ("sourceA", "targetB")
)

ALTER TABLE "A_b_id__B" ADD CONSTRAINT "A_FK_Source" FOREIGN KEY ("sourceA") REFERENCES "A" ("id") ON UPDATE CASCADE ON DELETE CASCADE DEFERRABLE;
ALTER TABLE "A_b_id__B" ADD CONSTRAINT "B_FK_Target" FOREIGN KEY ("targetB") REFERENCES "B" ("id") ON UPDATE CASCADE ON DELETE CASCADE DEFERRABLE;
```

### A [0..\*] --> [n..\*] B

```
   _ _ _ _            (>1)(>1)  _ _ _ _ 
  |       | [0..*]     [n..*]  |       |
  |   A   |---------- -------->|   B   |
  |_ _ _ _| prop_a     prop_b  |_ _ _ _|

DTO:  A.prop_b
POCO: A.prop_b
SQL:  A.prop_a__B -> Junction Table
```

#### DTO

```
public class A {

    /// <summary>
    /// Gets or sets the unique identifiers of <see cref="B"/>
    /// </summary>
    public List<Guid> Prop_b { get; set; }
}

public class B {
    // B does not know of A
}
```

#### POCO

```
public class A {

    /// <summary>
    /// Gets or sets the unique identifiers of <see cref="B"/>
    /// </summary>
    public List<B> Prop_b { get; set; }
}

public class B {
    // B does not know of A
}
```

#### SQL

```
CREATE TABLE "A" (
    id UUID PRIMARY KEY
)

CREATE TABLE "B" (
    id UUID PRIMARY KEY
)

CREATE TABLE "A_b_id__B"
(
    "sourceA" UUID NOT NULL,
    "targetB" UUID NOT NULL,
    PRIMARY KEY ("sourceA", "targetB")
)

ALTER TABLE "A_b_id__B" ADD CONSTRAINT "A_FK_Source" FOREIGN KEY ("sourceA") REFERENCES "A" ("id") ON UPDATE CASCADE ON DELETE CASCADE DEFERRABLE;
ALTER TABLE "A_b_id__B" ADD CONSTRAINT "B_FK_Target" FOREIGN KEY ("targetB") REFERENCES "B" ("id") ON UPDATE CASCADE ON DELETE CASCADE DEFERRABLE;
```

### A [1..\*] --> [0..1] B

```
   _ _ _ _                      _ _ _ _ 
  |       | [1..*]     [0..1]  |       |
  |   A   |------------------->|   B   |
  |_ _ _ _| prop_a     prop_b  |_ _ _ _|

DTO:  A.prop_b
POCO: A.prop_b
SQL:  B.prop_a
```

#### DTO

```
public class A {

    /// <summary>
    /// Gets or sets the unique identifiers of <see cref="B"/>
    /// </summary>
    public Guid? Prop_b { get; set; }
}

public class B {
    // B does not know of A
}
```

#### POCO

```
public class A {

    /// <summary>
    /// Gets or sets the unique identifiers of <see cref="B"/>
    /// </summary>
    public B? Prop_b { get; set; }
}

public class B {
    // B does not know of A
}
```

#### SQL

```
CREATE TABLE "A" (
    id UUID PRIMARY KEY,
    b_id UUID
)

CREATE TABLE "B" (
    id UUID PRIMARY KEY
)

ALTER TABLE "A" ADD CONSTRAINT fk_b FOREIGN KEY (b_id) REFERENCES "B"("id") DEFERRABLE;
```

### A [1..\*] --> [1..1] B

```
   _ _ _ _                      _ _ _ _ 
  |       | [1..*]     [1..1]  |       |
  |   A   |------------------->|   B   |
  |_ _ _ _| prop_a     prop_b  |_ _ _ _|

DTO:  A.prop_b
POCO: A.prop_b
SQL:  B.prop_a
```

#### DTO

```
public class A {

    /// <summary>
    /// Gets or sets the unique identifiers of <see cref="B"/>
    /// </summary>
    public Guid Prop_b { get; set; }
}

public class B {
    // B does not know of A
}
```

#### POCO

```
public class A {

    /// <summary>
    /// Gets or sets the unique identifiers of <see cref="B"/>
    /// </summary>
    public B Prop_b { get; set; }
}

public class B {
    // B does not know of A
}
```

#### SQL

```
CREATE TABLE "A" (
    id UUID PRIMARY KEY,
    b_id UUID NOT NULL
)

CREATE TABLE "B" (
    id UUID PRIMARY KEY
)

ALTER TABLE "A" ADD CONSTRAINT fk_b FOREIGN KEY (b_id) REFERENCES "B"("id") DEFERRABLE;
```

### A [1..\*] --> [0..\*] B

```
   _ _ _ _                (>1)  _ _ _ _ 
  |       | [1..*]     [0..*]  |       |
  |   A   |------------------->|   B   |
  |_ _ _ _| prop_a     prop_b  |_ _ _ _|

DTO:  A.prop_b
POCO: A.prop_b
SQL:  A_prop_a__B -> Many to Many table
```

#### DTO

```
public class A {

    /// <summary>
    /// Gets or sets the unique identifiers of <see cref="B"/>
    /// </summary>
    public List<Guid> Prop_b { get; set; }
}

public class B {
    // B does not know of A
}
```

#### POCO

```
public class A {

    /// <summary>
    /// Gets or sets the unique identifiers of <see cref="B"/>
    /// </summary>
    public List<B> Prop_b { get; set; }
}

public class B {
    // B does not know of A
}
```

#### SQL

```
CREATE TABLE "A" (
    id UUID PRIMARY KEY
)

CREATE TABLE "B" (
    id UUID PRIMARY KEY
)

CREATE TABLE "A_b_id__B"
(
    "sourceA" UUID NOT NULL,
    "targetB" UUID NOT NULL,
    PRIMARY KEY ("sourceA", "targetB")
)

ALTER TABLE "A_b_id__B" ADD CONSTRAINT "A_FK_Source" FOREIGN KEY ("sourceA") REFERENCES "A" ("id") ON UPDATE CASCADE ON DELETE CASCADE DEFERRABLE;
ALTER TABLE "A_b_id__B" ADD CONSTRAINT "B_FK_Target" FOREIGN KEY ("targetB") REFERENCES "B" ("id") ON UPDATE CASCADE ON DELETE CASCADE DEFERRABLE;
```

### A [1..\*] --> [1..\*] B

```
   _ _ _ _                (>1)  _ _ _ _ 
  |       | [1..*]     [1..*]  |       |
  |   A   |---------- -------->|   B   |
  |_ _ _ _| prop_a     prop_b  |_ _ _ _|

DTO:  A.prop_b
POCO: A.prop_b
SQL:  A_prop_a__B -> Many to Many table
```

#### DTO

```
public class A {

    /// <summary>
    /// Gets or sets the unique identifiers of <see cref="B"/>
    /// </summary>
    public List<Guid> Prop_b { get; set; }
}

public class B {
    // B does not know of A
}
```

#### POCO

```
public class A {

    /// <summary>
    /// Gets or sets the unique identifiers of <see cref="B"/>
    /// </summary>
    public List<B> Prop_b { get; set; }
}

public class B {
    // B does not know of A
}
```

#### SQL

```
CREATE TABLE "A" (
    id UUID PRIMARY KEY
)

CREATE TABLE "B" (
    id UUID PRIMARY KEY
)

CREATE TABLE "A_b_id__B"
(
    "sourceA" UUID NOT NULL,
    "targetB" UUID NOT NULL,
    PRIMARY KEY ("sourceA", "targetB")
)

ALTER TABLE "A_b_id__B" ADD CONSTRAINT "A_FK_Source" FOREIGN KEY ("sourceA") REFERENCES "A" ("id") ON UPDATE CASCADE ON DELETE CASCADE DEFERRABLE;
ALTER TABLE "A_b_id__B" ADD CONSTRAINT "B_FK_Target" FOREIGN KEY ("targetB") REFERENCES "B" ("id") ON UPDATE CASCADE ON DELETE CASCADE DEFERRABLE;
```

### A [1..\*] --> [n..\*] B

```
   _ _ _ _            (>1)(>1)  _ _ _ _ 
  |       | [1..*]     [n..*]  |       |
  |   A   |------------------->|   B   |
  |_ _ _ _| prop_a     prop_b  |_ _ _ _|

DTO:  A.prop_b
POCO: A.prop_b
SQL:  A_prop_a__B -> Many to Many table
```

#### DTO

```
public class A {

    /// <summary>
    /// Gets or sets the unique identifiers of <see cref="B"/>
    /// </summary>
    public List<Guid> Prop_b { get; set; }
}

public class B {
    // B does not know of A
}
```

#### POCO

```
public class A {

    /// <summary>
    /// Gets or sets the unique identifiers of <see cref="B"/>
    /// </summary>
    public List<B> Prop_b { get; set; }
}

public class B {
    // B does not know of A
}
```

#### SQL

```
CREATE TABLE "A" (
    id UUID PRIMARY KEY
)

CREATE TABLE "B" (
    id UUID PRIMARY KEY
)

CREATE TABLE "A_b_id__B"
(
    "sourceA" UUID NOT NULL,
    "targetB" UUID NOT NULL,
    PRIMARY KEY ("sourceA", "targetB")
)

ALTER TABLE "A_b_id__B" ADD CONSTRAINT "A_FK_Source" FOREIGN KEY ("sourceA") REFERENCES "A" ("id") ON UPDATE CASCADE ON DELETE CASCADE DEFERRABLE;
ALTER TABLE "A_b_id__B" ADD CONSTRAINT "B_FK_Target" FOREIGN KEY ("targetB") REFERENCES "B" ("id") ON UPDATE CASCADE ON DELETE CASCADE DEFERRABLE;
```

### A [n..\*] --> [0..1] B

```
   _ _ _ _                      _ _ _ _ 
  |       | [n..*]     [0..1]  |       |
  |   A   |------------------->|   B   |
  |_ _ _ _| prop_a     prop_b  |_ _ _ _|

DTO:  A.prop_b
POCO: A.prop_b
SQL:  A_prop_b -> because of single reference value on A side
```

#### DTO

```
public class A {

    /// <summary>
    /// Gets or sets the unique identifiers of <see cref="B"/>
    /// </summary>
    public Guid? Prop_b { get; set; }
}

public class B {
    // B does not know of A
}
```

#### POCO

```
public class A {

    /// <summary>
    /// Gets or sets the unique identifiers of <see cref="B"/>
    /// </summary>
    public B? Prop_b { get; set; }
}

public class B {
    // B does not know of A
}
```

#### SQL

```
CREATE TABLE "A" (
    id UUID PRIMARY KEY,
    b_id UUID
)

CREATE TABLE "B" (
    id UUID PRIMARY KEY
)

ALTER TABLE "A" ADD CONSTRAINT fk_b FOREIGN KEY (b_id) REFERENCES "B"("id") DEFERRABLE;
```

### A [n..\*] --> [1..1] B

```
   _ _ _ _                      _ _ _ _ 
  |       | [n..*]     [1..1]  |       |
  |   A   |------------------->|   B   |
  |_ _ _ _| prop_a     prop_b  |_ _ _ _|

DTO:  A.prop_b
POCO: A.prop_b
SQL:  A_prop_b -> because of single reference value on A side
```

#### DTO

```
public class A {

    /// <summary>
    /// Gets or sets the unique identifiers of <see cref="B"/>
    /// </summary>
    public Guid Prop_b { get; set; }
}

public class B {
    // B does not know of A
}
```

#### POCO

```
public class A {

    /// <summary>
    /// Gets or sets the unique identifiers of <see cref="B"/>
    /// </summary>
    public B Prop_b { get; set; }
}

public class B {
    // B does not know of A
}
```

#### SQL

```
CREATE TABLE "A" (
    id UUID PRIMARY KEY,
    b_id UUID NOT NULL
)

CREATE TABLE "B" (
    id UUID PRIMARY KEY
)

ALTER TABLE "A" ADD CONSTRAINT fk_b FOREIGN KEY (b_id) REFERENCES "B"("id") DEFERRABLE;
```

### A [n..\*] --> [0..\*] B

```
   _ _ _ _                (>1)  _ _ _ _ 
  |       | [n..*]     [0..*]  |       |
  |   A   |------------------->|   B   |
  |_ _ _ _| prop_a     prop_b  |_ _ _ _|

DTO:  A.prop_b
POCO: A.prop_b
SQL:  A_prop_a__B -> Junction Table
```

#### DTO

```
public class A {

    /// <summary>
    /// Gets or sets the unique identifiers of <see cref="B"/>
    /// </summary>
    public List<Guid> Prop_b { get; set; }
}

public class B {
    // B does not know of A
}
```

#### POCO

```
public class A {

    /// <summary>
    /// Gets or sets the unique identifiers of <see cref="B"/>
    /// </summary>
    public List<B> Prop_b { get; set; }
}

public class B {
    // B does not know of A
}
```

#### SQL

```
CREATE TABLE "A" (
    id UUID PRIMARY KEY
)

CREATE TABLE "B" (
    id UUID PRIMARY KEY
)

CREATE TABLE "A_b_id__B"
(
    "sourceA" UUID NOT NULL,
    "targetB" UUID NOT NULL,
    PRIMARY KEY ("sourceA", "targetB")
)

ALTER TABLE "A_b_id__B" ADD CONSTRAINT "A_FK_Source" FOREIGN KEY ("sourceA") REFERENCES "A" ("id") ON UPDATE CASCADE ON DELETE CASCADE DEFERRABLE;
ALTER TABLE "A_b_id__B" ADD CONSTRAINT "B_FK_Target" FOREIGN KEY ("targetB") REFERENCES "B" ("id") ON UPDATE CASCADE ON DELETE CASCADE DEFERRABLE;
```

### A [n..\*] --> [1..\*] B

```
   _ _ _ _                (>1)  _ _ _ _ 
  |       | [n..*]     [1..*]  |       |
  |   A   |---------- -------->|   B   |
  |_ _ _ _| prop_a     prop_b  |_ _ _ _|

DTO:  A.prop_b
POCO: A.prop_b
SQL:  A_prop_a__B -> Junction Table
```

#### DTO

```
public class A {

    /// <summary>
    /// Gets or sets the unique identifiers of <see cref="B"/>
    /// </summary>
    public List<Guid> Prop_b { get; set; }
}

public class B {
    // B does not know of A
}
```

#### POCO

```
public class A {

    /// <summary>
    /// Gets or sets the unique identifiers of <see cref="B"/>
    /// </summary>
    public List<B> Prop_b { get; set; }
}

public class B {
    // B does not know of A
}
```

#### SQL

```
CREATE TABLE "A" (
    id UUID PRIMARY KEY
)

CREATE TABLE "B" (
    id UUID PRIMARY KEY
)

CREATE TABLE "A_b_id__B"
(
    "sourceA" UUID NOT NULL,
    "targetB" UUID NOT NULL,
    PRIMARY KEY ("sourceA", "targetB")
)

ALTER TABLE "A_b_id__B" ADD CONSTRAINT "A_FK_Source" FOREIGN KEY ("sourceA") REFERENCES "A" ("id") ON UPDATE CASCADE ON DELETE CASCADE DEFERRABLE;
ALTER TABLE "A_b_id__B" ADD CONSTRAINT "B_FK_Target" FOREIGN KEY ("targetB") REFERENCES "B" ("id") ON UPDATE CASCADE ON DELETE CASCADE DEFERRABLE;
```

### A [n..\*] --> [n..\*] B

```
   _ _ _ _            (>1)(>1)  _ _ _ _ 
  |       | [n..*]     [n..*]  |       |
  |   A   |---------- -------->|   B   |
  |_ _ _ _| prop_a     prop_b  |_ _ _ _|

DTO:  A.prop_b
POCO: A.prop_b
SQL:  A_prop_a__B -> Junction Table
```

#### DTO

```
public class A {

    /// <summary>
    /// Gets or sets the unique identifiers of <see cref="B"/>
    /// </summary>
    public List<Guid> Prop_b { get; set; }
}

public class B {
    // B does not know of A
}
```

#### POCO

```
public class A {

    /// <summary>
    /// Gets or sets the unique identifiers of <see cref="B"/>
    /// </summary>
    public List<B> Prop_b { get; set; }
}

public class B {
    // B does not know of A
}
```

#### SQL

```
CREATE TABLE "A" (
    id UUID PRIMARY KEY
)

CREATE TABLE "B" (
    id UUID PRIMARY KEY
)

CREATE TABLE "A_b_id__B"
(
    "sourceA" UUID NOT NULL,
    "targetB" UUID NOT NULL,
    PRIMARY KEY ("sourceA", "targetB")
)

ALTER TABLE "A_b_id__B" ADD CONSTRAINT "A_FK_Source" FOREIGN KEY ("sourceA") REFERENCES "A" ("id") ON UPDATE CASCADE ON DELETE CASCADE DEFERRABLE;
ALTER TABLE "A_b_id__B" ADD CONSTRAINT "B_FK_Target" FOREIGN KEY ("targetB") REFERENCES "B" ("id") ON UPDATE CASCADE ON DELETE CASCADE DEFERRABLE;
```

## Composite Aggregration

> [!IMPORTANT]
> Please note that for composite aggregation on the `owner` side we only support [1..1] as other multiplicities are not supported in our
modelling strategy and code generation.

We typicaly make use of the `ContainerList<T>`, this is a convenience collection that sets the `owner` or `container` object.


### A [1..1] ◆--> [0..1] B

```
   _ _ _ _                      _ _ _ _ 
  |       | [1..1]     [0..1]  |       |
  |   A   |◆------------------>|   B   |
  |_ _ _ _| prop_a     prop_b  |_ _ _ _|

DTO:  A.prop_b
      B.Container
POCO: A.prop_b
      B.Container
SQL:  B.prop_a
```

#### DTO

```
public class A {

    /// <summary>
    /// Gets or sets the unique identifier of <see cref="B"/>
    /// that may be contained by <see cref="A"/>
    /// </summary>
    public List<Guid> Prop_b { get; set; } = [];
}

public class B {

    /// <summary>
    /// The Container <see cref="A"/>
    /// </summary>
    public Guid Container { get; set; }
}
```

#### POCO

```
public class A {

    /// <summary>
    /// Initializes a new instance of the <see cref="A"/> class.
    /// </summary>
    public A()
    {
        this.Prop_b = new ContainerList<B>(this);
    }

    /// <summary>
    /// Gets or sets the instance of <see cref="B"/>
    /// that may be contained by <see cref="A"/>
    /// </summary>
    public ContainerList<B> Prop_b { get; set; };
}

public class B {

    /// <summary>
    /// The Container <see cref="A"/>
    /// </summary>
    public A Container { get; set; }
}
```

#### SQL

```
CREATE TABLE "A" (
    id UUID PRIMARY KEY
)

CREATE TABLE "B" (
    id UUID PRIMARY KEY,
    a_id UUID NOT NULL
)

ALTER TABLE "B" ADD CONSTRAINT fk_a FOREIGN KEY (a_id) REFERENCES "A"("id") ON UPDATE CASCADE ON DELETE CASCADE DEFERRABLE;
```

### A [1..1] ◆--> [1..1] B

```
   _ _ _ _                      _ _ _ _ 
  |       | [1..1]     [1..1]  |       |
  |   A   |◆------------------>|   B   |
  |_ _ _ _| prop_a     prop_b  |_ _ _ _|

DTO:  A.prop_b
      B.Container
POCO: A.prop_b
      B.Container
SQL:  B.prop_a
```

#### DTO

```
public class A {

    /// <summary>
    /// Gets or sets the unique identifier of <see cref="B"/>
    /// that may be contained by <see cref="A"/>
    /// </summary>
    public List<Guid> Prop_b { get; set; } = [];
}

public class B {

    /// <summary>
    /// The Container <see cref="A"/>
    /// </summary>
    public Guid Container { get; set; }
}
```

#### POCO

```
public class A {

    /// <summary>
    /// Initializes a new instance of the <see cref="A"/> class.
    /// </summary>
    public A()
    {
        this.Prop_b = new ContainerList<B>(this);
    }

    /// <summary>
    /// Gets or sets the instance of <see cref="B"/>
    /// that may be contained by <see cref="A"/>
    /// </summary>
    public ContainerList<B> Prop_b { get; set; };
}

public class B {

    /// <summary>
    /// The Container <see cref="A"/>
    /// </summary>
    public A Container { get; set; }
}
```

#### SQL

```
CREATE TABLE "A" (
    id UUID PRIMARY KEY
)

CREATE TABLE "B" (
    id UUID PRIMARY KEY,
    a_id UUID NOT NULL
)

ALTER TABLE "B" ADD CONSTRAINT fk_a FOREIGN KEY (a_id) REFERENCES "A"("id") ON UPDATE CASCADE ON DELETE CASCADE DEFERRABLE;
```

### A [1..1] ◆--> [0..\*] B

```
   _ _ _ _                (>1)  _ _ _ _  
  |       | [1..1]     [0..*]   |       |
  |   A   |◆------------------->|   B   |
  |_ _ _ _| prop_a     prop_b   |_ _ _ _|

DTO:  A.prop_b
      B.Container
POCO: A.prop_b
      B.Container
SQL:  B.prop_a
```

#### DTO

```
public class A {

    /// <summary>
    /// Gets or sets the unique identifiers of <see cref="B"/>
    /// that are contained by <see cref="A"/>
    /// </summary>
    public List<Guid> Prop_b { get; set; } = [];
}

public class B {

    /// <summary>
    /// The Container <see cref="A"/>
    /// </summary>
    public Guid Container { get; set; }
}
```

#### POCO

```
public class A {

    /// <summary>
    /// Initializes a new instance of the <see cref="A"/> class.
    /// </summary>
    public A()
    {
        this.Prop_b = new ContainerList<B>(this);
    }

    /// <summary>
    /// Gets or sets the instance of <see cref="B"/>
    /// that may be contained by <see cref="A"/>
    /// </summary>
    public ContainerList<B> Prop_b { get; set; };
}

public class B {

    /// <summary>
    /// The Container <see cref="A"/>
    /// </summary>
    public A Container { get; set; }
}
```

#### SQL

```
CREATE TABLE "A" (
    id UUID PRIMARY KEY
)

CREATE TABLE "B" (
    id UUID PRIMARY KEY,
    a_id UUID NOT NULL
)

ALTER TABLE "B" ADD CONSTRAINT fk_a FOREIGN KEY (a_id) REFERENCES "A"("id") ON UPDATE CASCADE ON DELETE CASCADE DEFERRABLE;
```

### A [1..1] ◆--> [1..\*] B

```
   _ _ _ _                (>1)  _ _ _ _ 
  |       | [1..1]     [1..*]  |       |
  |   A   |◆--------- -------->|   B   |
  |_ _ _ _| prop_a     prop_b  |_ _ _ _|

DTO:  A.prop_b
      B.Container
POCO: A.prop_b
      B.Container
SQL:  B.prop_a
```

#### DTO

```
public class A {

    /// <summary>
    /// Gets or sets the unique identifiers of <see cref="B"/>
    /// that are contained by <see cref="A"/>
    /// </summary>
    public List<Guid> Prop_b { get; set; } = [];
}

public class B {

    /// <summary>
    /// The Container <see cref="A"/>
    /// </summary>
    public Guid Container { get; set; }
}
```

#### POCO

```
public class A {

    /// <summary>
    /// Initializes a new instance of the <see cref="A"/> class.
    /// </summary>
    public A()
    {
        this.Prop_b = new ContainerList<B>(this);
    }

    /// <summary>
    /// Gets or sets the instance of <see cref="B"/>
    /// that may be contained by <see cref="A"/>
    /// </summary>
    public ContainerList<B> Prop_b { get; set; };
}

public class B {

    /// <summary>
    /// The Container <see cref="A"/>
    /// </summary>
    public A Container { get; set; }
}
```

#### SQL

```
CREATE TABLE "A" (
    id UUID PRIMARY KEY
)

CREATE TABLE "B" (
    id UUID PRIMARY KEY,
    a_id UUID NOT NULL
)

ALTER TABLE "B" ADD CONSTRAINT fk_a FOREIGN KEY (a_id) REFERENCES "A"("id") ON UPDATE CASCADE ON DELETE CASCADE DEFERRABLE;
```

### A [1..1] ◆--> [n..\*] B

```
   _ _ _ _            (>1)(>1)  _ _ _ _ 
  |       | [1..1]     [n..*]  |       |
  |   A   |◆--------- -------->|   B   |
  |_ _ _ _| prop_a     prop_b  |_ _ _ _|

DTO:  A.prop_b
      B.Container
POCO: A.prop_b
      B.Container
SQL:  B.prop_a
```

#### DTO

```
public class A {

    /// <summary>
    /// Gets or sets the unique identifiers of <see cref="B"/>
    /// that are contained by <see cref="A"/>
    /// </summary>
    public List<Guid> Prop_b { get; set; } = [];
}

public class B {

    /// <summary>
    /// The Container <see cref="A"/>
    /// </summary>
    public Guid Container { get; set; }
}
```

#### POCO

```
public class A {

    /// <summary>
    /// Initializes a new instance of the <see cref="A"/> class.
    /// </summary>
    public A()
    {
        this.Prop_b = new ContainerList<B>(this);
    }

    /// <summary>
    /// Gets or sets the instance of <see cref="B"/>
    /// that may be contained by <see cref="A"/>
    /// </summary>
    public ContainerList<B> Prop_b { get; set; };
}

public class B {

    /// <summary>
    /// The Container <see cref="A"/>
    /// </summary>
    public A Container { get; set; }
}
```

#### SQL

```
CREATE TABLE "A" (
    id UUID PRIMARY KEY
)

CREATE TABLE "B" (
    id UUID PRIMARY KEY,
    a_id UUID NOT NULL
)

ALTER TABLE "B" ADD CONSTRAINT fk_a FOREIGN KEY (a_id) REFERENCES "A"("id") ON UPDATE CASCADE ON DELETE CASCADE DEFERRABLE;
```
