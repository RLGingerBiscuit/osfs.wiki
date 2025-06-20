A **G**lobal **D**escriptor **T**able (GDT) tells the CPU where various 'segments' are located in memory, their sizes, alongside information like what should be able to access them and whether they should be executable.

Each entry in the table is 8 bytes in size.

```c
struct gdt_descriptor {
  uint16_t limit_lo;
  uint16_t base_lo;
  uint8_t base_mid;
  uint8_t access;
  uint8_t limit_hi : 4;
  uint8_t flags : 4;
  uint8_t base_hi;
};
```

At a minimum, a null segment, a code segment, and a data segment must be present. Additionally, other segments can be provided, such as *user* code/data segments, and a **T**ask **S**tate **S**egment (TSS) for multitasking.

For simplicity, this kernel currently defines each 'segment' (excluding the TSS) as '*flat*'- That is, each segment covers all of available memory.