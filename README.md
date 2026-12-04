# programa-python
PROBLEMA_5
""" 
Fundamentos de Programacion - Codigo 213022 
Fase 5 - Evaluacion Final POA 
Problema 5: Horas trabajadas por equipo 
Autor: Yeison Abril Reyes 
"""
def calcular_total_y_clasificar(fila): 
""" 
Recibe una fila de la matriz: [Nombre, Lun, Mar, Mie, Jue, Vie]
Retorna (total_horas, clasificacion) 
""" 
# Suma de las horas de Lunes a Viernes (posiciones 1 a 5) 
total = sum(fila[1:]) 
# Logica de negocio 
if total > 40: 
clasificacion = "Sobretiempo" 
else: 
clasificacion = "Horario estandar" 
return total, clasificacion

def main(): 
# Matriz: [Nombre del recurso, Lunes, Martes, Miercoles, Jueves, Viernes]
# 4 recursos con valores numericos 
matriz = [ 
["Ana Garcia", 8, 8, 8, 8, 8], # Total = 40 
["Carlos Lopez", 9, 9, 8, 9, 9], # Total = 44 
["Maria Torres", 7, 8, 7, 8, 7], # Total = 37 
["Juan Perez", 10, 9, 10, 8, 9], # Total = 46 
]

print("=" * 55) 
print("REPORTE SEMANAL DE HORAS TRABAJADAS") 
print("=" * 55) 
print(f"{'Recurso':<15} {'Total Horas':<15} {'Clasificacion'}")
print("-" * 55)

for fila in matriz: 
nombre = fila[0] 
total, clasificacion = calcular_total_y_clasificar(fila)
print(f"{nombre:<15} {total:<15} {clasificacion}")

print("=" * 55)

if __name__ == "__main__":
main()
