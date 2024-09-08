## Iteration 1 Domain Model
<img width="659" alt="ภาพถ่ายหน้าจอ 2567-09-08 เวลา 22 21 08" src="https://github.com/user-attachments/assets/245f2974-963a-4b38-a424-3cbaf4d67f90">

## Iteration 2 Domain Model
<img width="647" alt="ภาพถ่ายหน้าจอ 2567-09-08 เวลา 22 22 11" src="https://github.com/user-attachments/assets/ef68dbf1-10e2-4f42-b5a2-897ca71f4faa">


## Iteration 3 Domain Model
<img width="678" alt="ภาพถ่ายหน้าจอ 2567-09-08 เวลา 22 24 20" src="https://github.com/user-attachments/assets/8831259f-f043-4d9e-aca2-3439b1dce461">

```python
def votes(choice: Choice) -> int:
    """Return the total number of votes for this choice."""
    return Vote.objects.filter(choice=choice).count()
```
