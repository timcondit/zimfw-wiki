# Speed

Speed is extremely important and is something Zim takes pride in. Many users of Zsh frameworks complain of the slowness in gaining an interactive session. Below is a load-time comparison of many popular frameworks. 

The tests were done with almost the exact same modules/plugins on various machines. Each load-time test was run 100 times to get the best possible results. The tests were run with `for i in {1..100}; do time -ic 'exit'; done`. The script that generated these results can be found here: https://github.com/Eriner/zsh-framework-benchmark

The associated framework settings and raw results can be seen by clicking the name of a framework in the chart below. The default configurations for each framework are changed only slightly from their default. This is to match feature-parity against the baseline, Zim.

## Comparison

#### Raspberry Pi 2 (overclocked to ‘turbo’ preset)
```
The average startup time for oh-my-zsh is: 1.263948333333333
The average startup time for zplug is: 1.3285799999999985
The average startup time for prezto is: 0.89286727272727551
The average startup time for zim is: 0.61476090909091163
```

#### Desktop (HDD, AMD 8-core @5GHz)
```
The average startup time for oh-my-zsh is: 0.10499009900990101
The average startup time for zplug is: 0.11785148514851501
The average startup time for prezto is: 0.093247524752475261
The average startup time for zim is: 0.067990196078431459
```

#### Laptop (SSD, Lenovo X1 Carbon Gen 3)
```
The average startup time for oh-my-zsh is: 0.08309999999999937
The average startup time for zplug is: 0.090759999999999993
The average startup time for prezto is: 0.071940000000000004
The average startup time for zim is: 0.053629999999999969
```

#### Server (HDD, Intel 8-core @2.4GHz)
```
The average startup time for oh-my-zsh is: 0.81906000000000034
The average startup time for zplug is: 0.91442999999999997
The average startup time for prezto is: 0.73892999999999953
The average startup time for zim is: 0.38811000000000023
```
