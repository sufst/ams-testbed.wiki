Python 3 script for generating data to test an AMS. Config file used to describe how to generate data

Generates voltage, current and temperature values between 0 and given maximum, varied by a gaussian distribution for noise as described. Follows a triangle wave trend line for now, needs to be edited to reflect realistic data once we have an idea of realistic data.

The data will be streamed to an AMS with serial connections as well as getting used for the simulation.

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

To run
`usage: test_data.py <configuration file>`

Outputs a csv file

```
Time (ms),Voltage (V) ,Current (A),Temperature (C)
------------------record 1------------------------
------------------record 2------------------------
------------------record 3------------------------
                     ...
```