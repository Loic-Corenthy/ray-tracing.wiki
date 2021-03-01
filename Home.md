
# Welcome to the ray-tracing wiki!

## Illustration of the different test scenes and render durations

For each test scene, a render (1920 x 1080) is shown. The table below each illustration highlight render duration for different implementations:
* Single thread
* First attempt with multi threading (creating a thread for each pixel by batches of #_number of cores_ on the computer)
* Second attempt with multi threading (TBD)

### Scene 0
![Render scene 0 - 1 red sphere with white specular](https://github.com/Loic-Corenthy/ray-tracing/blob/feature/multi-threading-improvements/rendered%20test%20scenes/scene%200%20-%20single%20thread%20-%200_79677%20seconds.png)

|Single thread|Multi threading 1|Multi threading 2|
|:---:|:---:|:---:|
| 0.80 s | 45.48 s | ? |

***

### Scene 1
![Rendered scene 1 - 3 spheres (red, green and blue) with reflection](https://github.com/Loic-Corenthy/ray-tracing/blob/feature/multi-threading-improvements/rendered%20test%20scenes/scene%201%20-%20single%20thread%20-%202_20133%20seconds.png)

|Single thread|Multi threading 1|Multi threading 2|
|:---:|:---:|:---:|
| 2.20 s | 46.07 s | ? |

***

### Scene 2
![Render scene 2 - 4 spheres with a floor, multiple level of reflections and a blur effect](https://github.com/Loic-Corenthy/ray-tracing/blob/feature/multi-threading-improvements/rendered%20test%20scenes/scene%202%20-%20single%20thread%20-%20985_036%20seconds.png)

|Single thread|Multi threading 1|Multi threading 2|
|:---:|:---:|:---:|
| 985.04 s | 415.45 s | ? |

***

### Scene 3
![Render scene 3 - 4 spheres with different textures and a torus with a brown texture](https://github.com/Loic-Corenthy/ray-tracing/blob/feature/multi-threading-improvements/rendered%20test%20scenes/scene%203%20-%20single%20thread%20-%2013_6547%20seconds.png)

|Single thread|Multi threading 1|Multi threading 2|
|:---:|:---:|:---:|
| 13.65 s | 53.43 s | ? |

***

### Scene 4
![Render scene 4 - 3 spheres with reflection and a floor](https://github.com/Loic-Corenthy/ray-tracing/blob/feature/multi-threading-improvements/rendered%20test%20scenes/scene%204%20-%20single%20thread%20-%209_55434%20seconds.png)

|Single thread|Multi threading 1|Multi threading 2|
|:---:|:---:|:---:|
| 9.55 s | 48.18 s | ? |

***

### Scene 5
![Render scene 5 - 3 spheres with reflection](https://github.com/Loic-Corenthy/ray-tracing/blob/feature/multi-threading-improvements/rendered%20test%20scenes/scene%205%20-%20single%20thread%20-%205_96982%20seconds.png)

|Single thread|Multi threading 1|Multi threading 2|
|:---:|:---:|:---:|
| 5.97 s | 46.93 s | ? |

***

### Scene 6
![Render scene 6 - a torus with a floor and a yellow background](https://github.com/Loic-Corenthy/ray-tracing/blob/feature/multi-threading-improvements/rendered%20test%20scenes/scene%206%20-%20single%20thread%20-%2058_5909%20seconds.png)

|Single thread|Multi threading 1|Multi threading 2|
|:---:|:---:|:---:|
| 58.59 s | 86.54 s | ? |

***

### Scene 7
![Render scene 7 - multiple spheres refracted through a central sphere closer to the camera](https://github.com/Loic-Corenthy/ray-tracing/blob/feature/multi-threading-improvements/rendered%20test%20scenes/scene%207%20-%20single%20thread%20-%20223_096%20seconds.png)

|Single thread|Multi threading 1|Multi threading 2|
|:---:|:---:|:---:|
| 223.10 s | 239.05 s | ? |

***

### Scene 8
![Render scene 8 - 3 spheres with different textures](https://github.com/Loic-Corenthy/ray-tracing/blob/feature/multi-threading-improvements/rendered%20test%20scenes/scene%208%20-%20single%20thread%20-%203_36693%20seconds.png)

|Single thread|Multi threading 1|Multi threading 2|
|:---:|:---:|:---:|
| 3.37 s | 46.04 s | ? |

***

### Scene 9
![Render scene 9 - one dark red sphere in focus and one dark green sphere in the background out of focus](https://github.com/Loic-Corenthy/ray-tracing/blob/feature/multi-threading-improvements/rendered%20test%20scenes/scene%209%20-%20single%20thread%20-%2074_0146%20seconds.png)

|Single thread|Multi threading 1|Multi threading 2|
|:---:|:---:|:---:|
| 74.01 s | 123.74 s | ? |

***

### Scene 10
![Render scene 10 - representation of a face with simple 3D objects](https://github.com/Loic-Corenthy/ray-tracing/blob/feature/multi-threading-improvements/rendered%20test%20scenes/scene%2010%20-%20single%20thread%20-%2056_0934%20seconds.png)

|Single thread|Multi threading 1|Multi threading 2|
|:---:|:---:|:---:|
| 56.09 s | 76.53 s | ? |

***

### Scene 11
![Render scene 11 - 2 spheres and a floor with multiple point lights, of different colours](https://github.com/Loic-Corenthy/ray-tracing/blob/feature/multi-threading-improvements/rendered%20test%20scenes/scene%2011%20-%20single%20thread%20-%206_78263%20seconds.png)

|Single thread|Multi threading 1|Multi threading 2|
|:---:|:---:|:---:|
| 6.78 s | 47.73 s | ? |

***

### Scene 12
![Render scene 12 - 3 spheres, each one with a different level of reflection](https://github.com/Loic-Corenthy/ray-tracing/blob/feature/multi-threading-improvements/rendered%20test%20scenes/scene%2012%20-%20single%20thread%20-%206_85389%20seconds.png)

|Single thread|Multi threading 1|Multi threading 2|
|:---:|:---:|:---:|
| 6.85 s | 47.40 s | ? |

***

### Scene 13
![Render scene 13 - simple scene](https://github.com/Loic-Corenthy/ray-tracing/blob/feature/multi-threading-improvements/rendered%20test%20scenes/scene%2013%20-%20single%20thread%20-%203_15903%20seconds.png)

|Single thread|Multi threading 1|Multi threading 2|
|:---:|:---:|:---:|
| 3.16 s | 45.22 s | ? |

***

### Scene 14
![Render scene 14 - inside a room with a sphere refracting the outside above a table and other 3D objects around. There a "mirror" on the right wall](https://github.com/Loic-Corenthy/ray-tracing/blob/feature/multi-threading-improvements/rendered%20test%20scenes/scene%2014%20-%20single%20thread%20-%202773_3%20seconds.png)

|Single thread|Multi threading 1|Multi threading 2|
|:---:|:---:|:---:|
| 2773.3 s | 619.86 s | ? |

***

### Scene 15
![Render scene 15 - sphere refracting the environment (a pyramid) over a table](https://github.com/Loic-Corenthy/ray-tracing/blob/feature/multi-threading-improvements/rendered%20test%20scenes/scene%2015%20-%20single%20thread%20-%202744_95%20seconds.png)

|Single thread|Multi threading 1|Multi threading 2|
|:---:|:---:|:---:|
| 2744.95 s | 628.706 s | ? |
