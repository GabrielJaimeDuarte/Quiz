# Problema de la Mochila Fraccional

## Descripción del problema
Un aventurero tiene una mochila que puede soportar hasta **50 kg**.  
En su camino encuentra tres objetos, cada uno con un peso y un valor en monedas de oro:

| Objeto | Peso (kg) | Valor (monedas de oro) |
|:------:|:----------:|:----------------------:|
| A | 10 | 60 |
| B | 20 | 100 |
| C | 30 | 120 |

El objetivo es **maximizar el valor total** que puede llevar el aventurero sin exceder la capacidad de su mochila.

---

## Objetivo
Implementar un **algoritmo voraz (greedy)** que determine qué objetos y en qué fracción deben tomarse para obtener la **combinación óptima** de valor total.

---

## Lógica del algoritmo
1. Calcular la **razón valor/peso** para cada objeto.
2. Ordenar los objetos **de mayor a menor** según su razón valor/peso.
3. Tomar los objetos completos mientras haya capacidad disponible.
4. Si el siguiente objeto no cabe completamente, tomar solo la **fracción que falta** para llenar la mochila.

---

## Código en Python

```python
# Problema de la Mochila Fraccional

# Datos del problema
objetos = ['A', 'B', 'C']
pesos = [10, 20, 30]       # en Kg
valores = [60, 100, 120]   # en monedas de oro
capacidad = 50             # capacidad máxima de la mochila

# Calcular el valor por unidad de peso
razon_valor_peso = [v / p for v, p in zip(valores, pesos)]

# Ordenar los objetos según su razón valor/peso (de mayor a menor)
objetos_ordenados = sorted(zip(objetos, pesos, valores, razon_valor_peso),
                           key=lambda x: x[3],
                           reverse=True)

peso_actual = 0
valor_total = 0
mochila = []

print("Selección de objetos:")

# Algoritmo voraz
for obj, peso, valor, ratio in objetos_ordenados:
    if peso_actual + peso <= capacidad:
        mochila.append((obj, 1))  # 100% del objeto
        peso_actual += peso
        valor_total += valor
        print(f"- Se toma el objeto {obj} completo (Peso: {peso}, Valor: {valor})")
    else:
        fraccion = (capacidad - peso_actual) / peso
        mochila.append((obj, fraccion))
        valor_total += valor * fraccion
        peso_actual += peso * fraccion
        print(f"- Se toma {fraccion*100:.2f}% del objeto {obj} (Peso: {peso*fraccion:.2f}, Valor: {valor*fraccion:.2f})")
        break

print("\nResumen final:")
print(f"Peso total usado: {peso_actual} kg")
print(f"Valor total obtenido: {valor_total:.2f} monedas de oro")
print("Objetos seleccionados:", mochila)
