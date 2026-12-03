### Ray Tracer

This is a simple realization of a [ray tracing algorithm](https://en.wikipedia.org/wiki/Ray_tracing_(graphics)).

![cube.png](examples/cube2026.v5.png)


### Local illumination

$$
I(p) = K_a + K_e + al_0 \sum_{m \in lights} (K_dL_{diffuse}(p, m) + K_sL_{specular}(p, m)) + al_1I_{reflect} + al_2I_{refract}
$$

where

$$L_{diffuse}(p, m) = I_{m} \max(0, \mathbf{n} \cdot \mathbf{v}_L)$$

$\mathbf{n}$ is the normal at point $p$ on the surface; $\mathbf{v}_L$ is the direction pointing from point $p$ toward light source $m$,

$$L_{specular}(p, m) = I_{m} \max(0, \mathbf{v} \cdot \mathbf{v}_R)^{Ns}$$

$\mathbf{v}$ is direction pointing from point $p$ toward the viewer, such as a virtual camera; $\mathbf{v}_R$ is the direction a perfectly reflected light ray from light source $m$ would take at point $p$; $N_S$ is the specular exponent of the material.


### Materials

```
Ka, ambient color
Ke, emissive color
Kd, diffuse color
Ks, specular color
Ns, specular exponent

Ni, refraction index
Tr, transparency

al, albedo
```

### Object File

```
v x y z
vn x y z
vt x y z

f v1 v2 v3 ...
f v1/vt1 v2/vt2 v3/vt3 ...
f v1//vn1 v2//vn2 v3//vn3 ...
f v1/vt1/vn1 v2/vt2/vn2 v3/vt3/vn3 ...

S x y z radius

# Lights:
P x y z R G B
A x y z R G B u1 u2 u3 v1 v2 v3
```


<!-- 
### Post-processing

Tone mapping. $V_{in} = (r, g, b)$, and $C = max(r, g, b)$.

```math
V_{out} = \dfrac{V_{in}\left(1 + \dfrac{V_{in}}{C^2}\right)}{1 + V_{in}}.
```

Gamma correction.

```math
V_{gamma} = V_{out}^{\frac{1}{2.2}}.
```
 -->


### Build

```bash
cmake -B build -DCMAKE_BUILD_TYPE=RelWithDebInfo
cmake --build build
```


### Run

```bash
./build/rt --cfg=examples/cube.cfg
```
