<p align="center">
  <h1>M2Beats 2.0: Cuando el Movimiento se Encuentra con los Beats en Videos Cortos por Segunda Vez</h1>
</p>

<p align="center">
  <a href="https://zyc-cver.github.io/M2Beats-2.0/">
    <img src="https://img.shields.io/badge/Project-Repo-orange?logo=git" alt="Project">
  </a>
</p>

## Instalación

### 1. Crear un Entorno de Conda
```bash
conda create -n m2beats2 python=3.9 -y
conda activate m2beats2
```

### 2. Instalar los Paquetes Necesarios
```bash
pip install numpy==1.24.0 torch==1.12.1
```

## Modelo
Descarga nuestro modelo preentrenado desde [Google Drive](https://drive.google.com/drive/folders/1DsTspcqAeyAo-SJl2rfyV4k_PWm3Haer?usp=sharing).

## Conjunto de Datos
Descarga nuestro conjunto de datos desde [Google Drive](https://drive.google.com/file/d/1DkUsyZ58WW3TMauFbW7tggET46uFjP_g/view?usp=sharing).

El conjunto de datos sigue la estructura de directorios que se muestra a continuación:
```bash
AIST_M2B_2/
  ├── data_split/
  ├── test_data_split.csv
  ├── train_data_split.csv
```
Los videos originales y los datos de movimiento pueden descargarse desde [AIST++](https://google.github.io/aistplusplus_dataset/factsfigures.html)

## Evaluación
Ejecuta el siguiente comando para evaluar el modelo:
```bash
python eval.py --checkpoint checkpoints/params.pt --test AIST_M2B_2/train_data_split.csv --test_data AIST_M2B_2/data_split
```

## Prueba
### Probar con Datos de Muestra del Conjunto de Datos
```bash
python test.py --checkpoint checkpoints/params.pt --test AIST_M2B_2/train_data_split.csv --test_data AIST_M2B_2/data_split
```

### Probar con Tus Propios Datos
Si deseas probar con tus propios datos, necesitas extraer previamente los puntos clave 2D del ser humano a partir de los datos de video. Recomendamos usar [mmpose](https://github.com/open-mmlab/mmpose).

## Cita

Si consideras útil este trabajo, por favor cita:

```bibtex
@article{zhang2025m2beats,
  title={M2Beats 2.0: When motion meets beats in short-form videos twice},
  author={Zhang, Yongchang and Lv, Ao and He, Shuai and Zhang, Haiyang and Ming, Anlong},
  journal={Pattern Recognition},
  pages={111967},
  year={2025},
  publisher={Elsevier}
}
```
