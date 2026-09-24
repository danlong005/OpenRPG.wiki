# XML-INTO

`XML-INTO` parses an XML string into a data structure or array of data structures.
It uses the `%XML` BIF to specify the data source and parsing options.

### Basic Usage

```rpgle
DCL-DS order QUALIFIED;
  id       INT(10);
  customer VARCHAR(50);
  qty      INT(10);
END-DS;

DCL-S xml VARCHAR(500);
xml = '<order><id>1001</id><customer>Acme</customer><qty>25</qty></order>';

XML-INTO order %XML(xml : 'case=any');

DSPLY %CHAR(order.id);        // 1001
DSPLY order.customer;          // Acme
DSPLY %CHAR(order.qty);        // 25
```

### Options

| Option | Meaning |
|--------|---------|
| `case=any` | Case-insensitive element-to-field matching |
| `path=a/b/c` | Navigate into the XML tree before mapping |

Missing elements default to zero or blank. Unknown elements are ignored.

### PATH Option

Use `path=` to navigate past wrapper elements:

```rpgle
DCL-DS rec QUALIFIED;
  id   INT(10);
  name VARCHAR(40);
END-DS;

xml = '<response><data><record><id>5</id><name>Alice</name></record></data></response>';

XML-INTO rec %XML(xml : 'case=any path=response/data/record');

DSPLY %CHAR(rec.id);    // 5
DSPLY rec.name;          // Alice
```

### Array Target

Map a repeating XML element into an array DS. Use `path=` to name the parent
element, and the target DS array receives one element per child:

```rpgle
DCL-DS item QUALIFIED DIM(5);
  name  VARCHAR(30);
  qty   INT(10);
  price PACKED(9:2);
END-DS;

xml = '<items>' +
      '<item><name>Widget</name><qty>5</qty><price>19.99</price></item>' +
      '<item><name>Gadget</name><qty>3</qty><price>29.50</price></item>' +
      '</items>';

XML-INTO item %XML(xml : 'case=any path=items');

DSPLY (item(1).name + ' qty=' + %CHAR(item(1).qty));   // Widget qty=5
DSPLY (item(2).name + ' qty=' + %CHAR(item(2).qty));   // Gadget qty=3
```

Use `DIM(*VAR: n)` to handle a variable number of elements:

```rpgle
DCL-DS emp QUALIFIED DIM(*VAR: 50);
  id   INT(10);
  name VARCHAR(40);
END-DS;

XML-INTO emp %XML(xml : 'case=any path=employees');

DSPLY ('Count: ' + %CHAR(%ELEM(emp)));
```

### Nested Data Structures with LIKEDS

```rpgle
DCL-DS address QUALIFIED;
  street VARCHAR(50);
  city   VARCHAR(30);
  state  CHAR(2);
END-DS;

DCL-DS customer QUALIFIED;
  name VARCHAR(50);
  age  INT(10);
  addr LIKEDS(address);
END-DS;

xml = '<customer>' +
        '<name>Alice</name><age>30</age>' +
        '<addr><street>123 Main</street><city>Boston</city><state>MA</state></addr>' +
      '</customer>';

XML-INTO customer %XML(xml : 'case=any');

DSPLY customer.name;           // Alice
DSPLY customer.addr.city;      // Boston
DSPLY customer.addr.state;     // MA
```
