🚀
   *(Done.)*
</think>

# Benchmark de ECG
Implementación del autor de *Un Benchmark Integral para Series Temporales de Electrocardiograma* 

[[📄ACM MM 2025]](https://dl.acm.org/doi/pdf/10.1145/3746027.3754729) [[📄ARXIV]](https://arxiv.org/abs/2507.14206) [[⭐CODE]](https://github.com/ZhijiangTang/ECG-Benchmark) [[📂DATA]](https://drive.google.com/drive/folders/1_BGJd7fPOPBFjB98Opuo5dir-nc-U1Ww?usp=sharing)

### Introducción
El electrocardiograma (ECG) es crucial para evaluar la salud cardíaca y diagnosticar diversas enfermedades. Dado su formato de serie temporal, los datos de ECG a menudo se incorporan en conjuntos de datos de preentrenamiento para el entrenamiento de modelos de series temporales a gran escala. Sin embargo, los estudios existentes suelen pasar por alto sus características únicas y sus aplicaciones específicas, que difieren significativamente de otros datos de series temporales, lo que conduce a una comprensión incompleta de sus propiedades.
En este artículo, presentamos una investigación en profundidad de las señales de ECG y establecemos un benchmark integral, que incluye (1) categorizar sus aplicaciones posteriores en cuatro tareas de evaluación distintas, (2) identificar limitaciones en las métricas de evaluación tradicionales para el análisis de ECG e introducir una métrica novedosa; (3) evaluar modelos de series temporales de vanguardia (SOTA) y proponer una nueva arquitectura.
Experimentos exhaustivos demuestran que nuestro benchmark propuesto es integral y robusto. Los resultados validan la efectividad de la métrica y la arquitectura de modelo propuestas, estableciendo una base sólida para avanzar en la investigación del análisis de señales de ECG.


### Actualizaciones
:triangular_flag_on_post: **Noticias** (2025.12) Se ha liberado el código de evaluación y nuestro [[🧭Quick Start]](#quick-start).

:triangular_flag_on_post: **Noticias** (2025.12) Se ha liberado el benchmark [[📂DATA]](https://drive.google.com/drive/folders/1_BGJd7fPOPBFjB98Opuo5dir-nc-U1Ww?usp=sharing).

:triangular_flag_on_post: **Noticias** (2025.7) Aceptado en [[📄ACM MM 2025]](https://dl.acm.org/doi/pdf/10.1145/3746027.3754729).

### TODO
- [ ] Liberar datos de preentrenamiento y código
- [ ] Liberar modelos grandes de series temporales preentrenados en ECG


### Inicio Rápido
##### Paso 0. Preparar el entorno
Descarga [[📂DATA]](https://drive.google.com/drive/folders/1_BGJd7fPOPBFjB98Opuo5dir-nc-U1Ww?usp=sharing) a la carpeta ```Data```, descarga el modelo [[🤖FFD]](https://drive.google.com/drive/folders/1s7KUgkWNOkT0f8rB9sBjeq9u1snWWvuo) (para evaluación) a la carpeta ```checkpoints```.
```shell
pip install -r requirements.txt
```

##### Paso 1. Ejecutar la evaluación
```shell
python val_run.py \
    model=PSSM \
    data=ADFECGDB
```

#### Evaluar tu propio modelo
El framework ECG-Benchmark se muestra a continuación. Puedes seguir el [[🧭Tutorial]](tutorial/val_customized_model.ipynb) para evaluar tu propio modelo.

![framework](image/framework.png)


### Benchmark
[[Google Drive]](https://drive.google.com/drive/folders/1_BGJd7fPOPBFjB98Opuo5dir-nc-U1Ww?usp=sharing) [[Quark Drive]](https://pan.quark.cn/s/634a9fcfd25a)

Definimos un conjunto de evaluaciones diseñadas para el amplio rango de aplicaciones médicas del ECG, que incluyen cuatro tareas específicas:

1️⃣ **Clasificación** para el diagnóstico de enfermedades y predicción de eventos,

2️⃣ **Detección** para la localización de ondas clave (por ejemplo, onda P),

3️⃣ **Pronóstico** para la predicción de la dinámica del ECG,

4️⃣ **Generación** para la separación de ECG materno-fetal.
![benchmark](image/benchmark.png)

Estas tareas proporcionan un marco integral para la evaluación, y a continuación se detallan los conjuntos de datos utilizados para cada tarea en ECG-Benchmark. [[Google Drive]](https://drive.google.com/drive/folders/1_BGJd7fPOPBFjB98Opuo5dir-nc-U1Ww?usp=sharing) [[Quark Drive]](https://pan.quark.cn/s/634a9fcfd25a) han liberado los datos procesados utilizados para la evaluación.


| Tarea | Nombre | Descripción | # Muestras | # Sujetos | Canal | Frecuencia |
| -------------- | ---------------------------- | ------------ | -------- | --------- | ------- | --------- |
| Clasificación | **CPSC2018** [[📕Paper]](http://2018.icbeb.org/file/2018X_Feifei_An%20Open%20Access%20Database%20for%20Evaluating%20ECG%20abnormal%20classificaition%20algorithm.pdf)     | 7 | 205111   | 5847      | 12      | 500Hz     |
| Clasificación | **CPSC2021** [[📕Paper]](https://physionet.org/content/cpsc2021/1.0.0/)     | 3 | 330032   | 785       | 2       | 200Hz     |
| Clasificación | **AF** [[📕Paper]](https://physionet.org/content/challenge-2017/1.0.0/)          | 2 | 8400     | 35        | 7       | 125Hz     |
| Clasificación | **NIFEADB** [[📕Paper]](https://pubmed.ncbi.nlm.nih.gov/30602066/)     | 2 | 21293    | 26        | 6       | 1000Hz    |
| Clasificación | **RFAA** [[📕Paper]](https://pubmed.ncbi.nlm.nih.gov/27331073/)        | 4 | 38640    | 315       | 4       | 250Hz     |
| Clasificación | **SPB** [[📕Paper]](https://physionet.org/content/challenge-2020/1.0.2/training/st_petersburg_incart/)         | 6 | 34560    | 8         | 12      | 257Hz     |
| Detección | **FEPL** [[📕Paper]](https://www.nature.com/articles/s41597-020-0538-z)        | QRS fetal | 37080    | 20        | 10      | 500Hz     |
| Detección | **CPSC2020** [[📕Paper]](https://www.researchgate.net/publication/345142269_An_Open-Access_Long-Term_Wearable_ECG_Database_for_Premature_Ventricular_Contractions_and_Supraventricular_Premature_Beat_Detection)    | Onda T | 175782   | 10        | 1       | 400Hz     |
| Detección | **MITDB** [[📕Paper]](https://ieeexplore.ieee.org/document/932724)       | QRS | 20810    | 71        | 2       | 360Hz     |
| Detección | **MITPDB** [[📕Paper]](https://link.springer.com/chapter/10.1007/978-981-10-9038-7_72)      | Onda P | 4269     | 12        | 2       | 360Hz     |
| Detección | **NFE** [[📕Paper]](https://physionet.org/content/challenge-2013/1.0.0/)         | QRS fetal | 1200     | 25        | 4       | 1000Hz    |
| Detección | **SVDB** [[📕Paper]](https://ieeexplore.ieee.org/abstract/document/144257)        | QRS | 56160    | 78        | 2       | 128Hz     |
| Pronóstico | **CPSC2019** [[📕Paper]](http://2019.icbeb.org/file/10_09JMIHI09-2800.pdf)    |              | 2000     | 2000      | 1       | 500Hz     |
| Pronóstico | **RDBH** [[📕Paper]](https://ieeexplore.ieee.org/document/7043101)        |              | 22200    | 198       | 7       | 360Hz     |
| Pronóstico | **MIMICSub** [[📕Paper]](https://www.nature.com/articles/sdata201635)     |              | 5552708  | 1210      | 8       | 125Hz     |
| Pronóstico | **NFE** [[📕Paper]](https://physionet.org/content/challenge-2013/1.0.0/)                     |              | 5467     | 125       | 4       | 1000Hz    |
| Pronóstico | **DALIA** [[📕Paper]](https://archive.ics.uci.edu/dataset/495/ppg+dalia)                    |              | 25887    | 15        | 2       | 100Hz     |
| Pronóstico | **PTB** [[📕Paper]](https://www.degruyterbrill.com/document/doi/10.1515/bmte.1995.40.s1.317/html?srsltid=AfmBOorpVPy_6Tt8Adrbt2HRhRwcYMsov97Nb1F7DyO5pkkdfr0saGRt)                     |              | 130455   | 516       | 12      | 1000Hz    |
| Generación | **ADFECGDB** [[📕Paper]](https://pubmed.ncbi.nlm.nih.gov/25854665/)                | ECG materno | 1200     | 5         | 5       | 1000Hz    |
| Generación | **FEPL** [[📕Paper]](https://www.nature.com/articles/s41597-020-0538-z)                     | ECG materno | 7800     | 10        | 10      | 500Hz     |
| Generación | **BIDMC** [[📕Paper]](https://ieeexplore.ieee.org/document/7748483)                    | PPG | 4992     | 52        | 7       | 125Hz     |
| Generación | **MITDB** [[📕Paper]](https://ieeexplore.ieee.org/document/932724)                    | ECG con ruido | 116196   | 69        | 2       | 360Hz     |
| Generación | **PTBXL** [[📕Paper]](https://physionet.org/content/ptb-xl/1.0.3/)                    | ECG con ruido | 262044   | 21837     | 12      | 500Hz     |
| Generación | **SST** [[📕Paper]](https://physionet.org/content/senssmarttech/1.0.0/)                     | PCG | 6760     | 338       | 9       | 1000Hz    |


### Enlaces relacionados     
*   [[💼 ECG-Benchmark]](https://github.com/ZhijiangTang/ECG-Benchmark)
*   [[🤖 ECG-Agent]](https://github.com/ZhijiangTang/ECG-Agent)
*   [[📖 A Comprehensive Benchmark for Electrocardiogram Time-Series]](https://arxiv.org/abs/2507.14206)

### Citación
Si este repositorio te resulta útil, por favor cita nuestro trabajo. 

```
@inproceedings{tang2025comprehensive,
  title={A Comprehensive Benchmark for Electrocardiogram Time-Series},
  author={Tang, Zhijiang and Qi, Jiaxin and Zheng, Yuhua and Huang, Jianqiang},
  booktitle={Proceedings of the 33rd ACM International Conference on Multimedia},
  pages={6490--6499},
  year={2025}
}
```

### Algo más
