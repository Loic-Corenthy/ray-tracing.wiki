# Welcome to the ray-tracing wiki!

## Illustration of the different test scenes and render duration

As mentioned in the readme, I decided to have a play with multi threading rendering with this code. The following subsections describe how the results in the section below were obtained.

### Single thread
The original implementation.

### Multi threading 1
The first attempt with multi threading simply created batches of #_number of cores_ threads to directly into the rendering loop. So, for example, for 10 cores available, it would create 10 threads, compute the color of 10 pixels, kill those threads, and start again until all pixels are coloured.

In the very simples cases, this implementation was pretty slow but in the most "complex" cases, it was faster than single thread rendering.

The main problem was that implementation didn't take synchronisation between threads into account so the results were not correct, see example below.

<p align="center">
<img src="https://github.com/Loic-Corenthy/ray-tracing/blob/main/rendered%20test%20scenes/Scene%2012%20bug%20multithreading.png" width="480" height="270">
</p>

### Multi threading 2
In the second implementation, [scoped_lock](https://en.cppreference.com/w/cpp/thread/scoped_lock) where used in the renderable primitives to prevent data race and ensure correct results. The rendering methods has also been updated to create all the threads at the beginning and have them running until the whole image is rendered.

This second implementation always rendered a correct image. However, it was sometimes slower than single thread rendering or multi threading 1.

### Multi threading 3
In the third implementation, I removed the scoped_lock from the renderable primitives and made the Color class member [atomic](https://en.cppreference.com/w/cpp/atomic/atomic) instead. This proved to also work, speeding up the rendering. I also assigned smaller batches of pixels to each thread. This was to avoid having some threads finishing their batch early and do nothing until all the other threads were done with their batches. For these results, the batches were arbitrarily divided by 10 compared with multi threading 2.

This third implementation always rendered a correct image and was also consistently similar or faster than the previous attempts.

## Results

For each test scene, a render (1920 x 1080) is shown. The table below each illustration highlights the render duration for the cases above mentioned.

### Scene 0
![Render scene 0 - 1 red sphere with white specular](https://github.com/Loic-Corenthy/ray-tracing/blob/main/rendered%20test%20scenes/scene%200%20-%20single%20thread%20-%200_79677%20seconds.png)

|Single thread|Multi threading 1|Multi threading 2|Multi threading 3|
|:---:|:---:|:---:|:---:|
| 0.80 s | 45.48 s | 3.15 s | 0.31 s |

***

### Scene 1
![Rendered scene 1 - 3 spheres (red, green and blue) with reflection](https://github.com/Loic-Corenthy/ray-tracing/blob/main/rendered%20test%20scenes/scene%201%20-%20single%20thread%20-%202_20133%20seconds.png)

|Single thread|Multi threading 1|Multi threading 2|Multi threading 3|
|:---:|:---:|:---:|:---:|
| 2.20 s | 46.07 s | 7.99 s | 0.64 s |

***

### Scene 2
![Render scene 2 - 4 spheres with a floor, multiple level of reflections and a blur effect](https://github.com/Loic-Corenthy/ray-tracing/blob/main/rendered%20test%20scenes/scene%202%20-%20single%20thread%20-%20985_036%20seconds.png)

|Single thread|Multi threading 1|Multi threading 2|Multi threading 3|
|:---:|:---:|:---:|:---:|
| 985.04 s | 415.45 s | 1908.78 s | 325.45 s |

***

### Scene 3
![Render scene 3 - 4 spheres with different textures and a torus with a brown texture](https://github.com/Loic-Corenthy/ray-tracing/blob/main/rendered%20test%20scenes/scene%203%20-%20single%20thread%20-%2013_6547%20seconds.png)

|Single thread|Multi threading 1|Multi threading 2|Multi threading 3|
|:---:|:---:|:---:|:---:|
| 13.65 s | 53.43 s | 11.48 s | 1.63 s |

***

### Scene 4
![Render scene 4 - 3 spheres with reflection and a floor](https://github.com/Loic-Corenthy/ray-tracing/blob/main/rendered%20test%20scenes/scene%204%20-%20single%20thread%20-%209_55434%20seconds.png)

|Single thread|Multi threading 1|Multi threading 2|Multi threading 3|
|:---:|:---:|:---:|:---:|
| 9.55 s | 48.18 s | 25.98 s | 3.87 s |

***

### Scene 5
![Render scene 5 - 3 spheres with reflection](https://github.com/Loic-Corenthy/ray-tracing/blob/main/rendered%20test%20scenes/scene%205%20-%20single%20thread%20-%205_96982%20seconds.png)

|Single thread|Multi threading 1|Multi threading 2|Multi threading 3|
|:---:|:---:|:---:|:---:|
| 5.97 s | 46.93 s | 19.87 s | 2.24 s |

***

### Scene 6
![Render scene 6 - a torus with a floor and a yellow background](https://github.com/Loic-Corenthy/ray-tracing/blob/main/rendered%20test%20scenes/scene%206%20-%20single%20thread%20-%2058_5909%20seconds.png)

|Single thread|Multi threading 1|Multi threading 2|Multi threading 3|
|:---:|:---:|:---:|:---:|
| 58.59 s | 86.54 s | 13.99 s | 5.48 s |

***

### Scene 7
![Render scene 7 - multiple spheres refracted through a central sphere closer to the camera](https://github.com/Loic-Corenthy/ray-tracing/blob/main/rendered%20test%20scenes/scene%207%20-%20single%20thread%20-%20223_096%20seconds.png)

|Single thread|Multi threading 1|Multi threading 2|Multi threading 3|
|:---:|:---:|:---:|:---:|
| 223.10 s | 239.05 s | 396.87 s | 71.43 s |

***

### Scene 8
![Render scene 8 - 3 spheres with different textures](https://github.com/Loic-Corenthy/ray-tracing/blob/main/rendered%20test%20scenes/scene%208%20-%20single%20thread%20-%203_36693%20seconds.png)

|Single thread|Multi threading 1|Multi threading 2|Multi threading 3|
|:---:|:---:|:---:|:---:|
| 3.37 s | 46.04 s | 2.33 s | 0.87 s |

***

### Scene 9
![Render scene 9 - one dark red sphere in focus and one dark green sphere in the background out of focus](https://github.com/Loic-Corenthy/ray-tracing/blob/main/rendered%20test%20scenes/scene%209%20-%20single%20thread%20-%2074_0146%20seconds.png)

|Single thread|Multi threading 1|Multi threading 2|Multi threading 3|
|:---:|:---:|:---:|:---:|
| 74.01 s | 123.74 s | 185.08 s | 23.31 s |

***

### Scene 10
![Render scene 10 - representation of a face with simple 3D objects](https://github.com/Loic-Corenthy/ray-tracing/blob/main/rendered%20test%20scenes/scene%2010%20-%20single%20thread%20-%2056_0934%20seconds.png)

|Single thread|Multi threading 1|Multi threading 2|Multi threading 3|
|:---:|:---:|:---:|:---:|
| 56.09 s | 76.53 s | 7.31 s | 4.86 s |

***

### Scene 11
![Render scene 11 - 2 spheres and a floor with multiple point lights, of different colours](https://github.com/Loic-Corenthy/ray-tracing/blob/main/rendered%20test%20scenes/scene%2011%20-%20single%20thread%20-%206_78263%20seconds.png)

|Single thread|Multi threading 1|Multi threading 2|Multi threading 3|
|:---:|:---:|:---:|:---:|
| 6.78 s | 47.73 s | 20.20 s | 3.04 s |

***

### Scene 12
![Render scene 12 - 3 spheres, each one with a different level of reflection](https://github.com/Loic-Corenthy/ray-tracing/blob/main/rendered%20test%20scenes/scene%2012%20-%20single%20thread%20-%206_85389%20seconds.png)

|Single thread|Multi threading 1|Multi threading 2|Multi threading 3|
|:---:|:---:|:---:|:---:|
| 6.85 s | 47.40 s | 17.81 s | 1.80 s |

***

### Scene 13
![Render scene 13 - simple scene](https://github.com/Loic-Corenthy/ray-tracing/blob/main/rendered%20test%20scenes/scene%2013%20-%20single%20thread%20-%203_15903%20seconds.png)

|Single thread|Multi threading 1|Multi threading 2|Multi threading 3|
|:---:|:---:|:---:|:---:|
| 3.16 s | 45.22 s | 1.75 s| 1.15 s |

***

### Scene 14
![Render scene 14 - inside a room with a sphere refracting the outside above a table and other 3D objects around. There a "mirror" on the right wall](https://github.com/Loic-Corenthy/ray-tracing/blob/main/rendered%20test%20scenes/scene%2014%20-%20single%20thread%20-%202773_3%20seconds.png)

|Single thread|Multi threading 1|Multi threading 2|Multi threading 3|
|:---:|:---:|:---:|:---:|
| 2773.3 s | 619.86 s | 1548.2 s |  378.90 s |

***

### Scene 15
![Render scene 15 - sphere refracting the environment (a pyramid) over a table](https://github.com/Loic-Corenthy/ray-tracing/blob/main/rendered%20test%20scenes/scene%2015%20-%20single%20thread%20-%202744_95%20seconds.png)

|Single thread|Multi threading 1|Multi threading 2|Multi threading 3|
|:---:|:---:|:---:|:---:|
| 2744.95 s | 628.706 s | 1035.56 s | 327.39 s |
