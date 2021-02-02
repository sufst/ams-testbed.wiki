For generating data to test an AMS. Config file used to describe how to generate data

```yml
data-path: "test_data"
number-of-entries: 1000

voltage:
  maximum: 300
  noise-distribution:
    standard-deviation: 5
    mean: 0

current:
  maximum: 20
  noise-distribution:
    standard-deviation: 0.5
    mean: 0

temperature:
  maximum: 100
  noise-distribution:
    standard-deviation: 2
    mean: 0
```

Outputs a csv file

```
Time (ms),Voltage (V) ,Current (A),Temperature (C)
------------------record 1------------------------
------------------record 2------------------------
------------------record 3------------------------
                     ...
```