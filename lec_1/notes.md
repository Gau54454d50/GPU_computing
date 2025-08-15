# Lecture 1 : Introduction

 ### Processor Trends:
 . Over years number of transistors dounled per year than 2 years 
 . But clock frequency couldn't be doubled due to heat and energy loss from switching transistors
 . Hence cpu and other hardware started having multiple cores which would simultaneously compute
 . This lead to rise of parallel processing and is necessary now to completely utilize current hardware

 ### Design Approaches:
 | Latency-Oriented Design | Throughput-Oriented Design |
 | :---------------------: | :------------------------: |
 | Minimize time taken for performing single task | Maximize the number of tasks that can be performed in given time frame|
 | Ex: Sports Car, CPU | Ex. Bus, GPU |	
 | CPU's Have few  Powerful ALU's that reduces operation latency | GPU's have many ALU's which means long latency and high throughput which is further increased with heavy piplinging|
 | Large Caches which allows faster memory access | Small Caches which means more space for ALU's |
 | Sophisticated control hardware for branch prediction and Data forwarding, out of order exectuion| Simple control unit for more area dedicated to computation |
 | Modest multithreading to hide short latency | Massive number of threads to hide the very high latency ! | 

