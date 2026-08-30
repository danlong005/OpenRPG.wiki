# Variables and Constants

### Variables

```rpgle
DCL-S counter INT(10);
DCL-S name VARCHAR(50) INZ('Default');
DCL-S rate PACKED(7:2) INZ(15.50);
DCL-S isActive IND INZ(*ON);
```

### Named Constants

```rpgle
DCL-C MAX_SIZE 100;
DCL-C GREETING 'Hello';
DCL-C PI 3.14159;
```

### Figurative Constants

| Constant | Description |
|----------|-------------|
| `*BLANKS` | Empty string / spaces |
| `*ZEROS` | Numeric zero or string of zeros |
| `*HIVAL` | Maximum value for the type |
| `*LOVAL` | Minimum value for the type |
| `*ON` | Boolean true / '1' |
| `*OFF` | Boolean false / '0' |
| `*NULL` | Null pointer |
| `*ALL'x'` | Repeated character pattern |
