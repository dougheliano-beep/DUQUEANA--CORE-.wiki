Simulación Post-Clásica de
p53 (TP53) - Duqueana Core


(versión totalmente copiable)


Introducción


La proteína p53, conocida como e/ guardian
del genoma, es uno de los sistemas
biológicos más complejos de modelar
debido a su desorden intrínseco, su
arquitectura tetramérica y la presencia de
mutaciones hotspot asociadas al cáncer
humano.


Los métodos clásicos requieren memoria
exponencial y hardware especializado,


Duqueana Core introduce un enfoque
post-clásico, basado en:


• Doulitas (128 bytes)
• MREI (Método de Resolución Exacta
Iterada)


permitiendo simular p53 en hardware
estándar con reducciones de RAM del 65%
al 81%.


Representación Post-Clásica de p53


Doulitas como unidades atómicas


Cada aminoácido se representa como una
Doulita, codificando:


.estado,
• topología,
• energía relativa,
• modificaciones funcionales.


Esto reemplaza matrices densas por grafos
iterables, reduciendo la huella de memoria
a ~50 KB para p53 completa.


Lotes MREI por dominios


Duqueana Core estructura p53 en 6
dominios:


• TAD
.PRD
• BD
• LS
• OD
•CTD


Cada dominio se procesa como un lote
MREI, permitiendo evaluar:


• estabilidad conformacional,
• afinidad por ADN
• tetramerización,
• predicción funcional.


Mutaciones Hotspot (COSMIC/
TCGA)


El simulador exclusivo p53-MREI evalúa las
mutaciones:


• R175H
.G245S
.R248Q
• R273H
• R282W


Estas se inyectan como perturbaciones
topológicas, alterando estabilidad y
función.


Resultados


• Reducción de RAM: 65% (Pro) / 81%
(Enterprise)
• Tiempo de ejecución: < 80 ms en CPU
estándar
• Predicciones funcionales:
• R273H -> MUTANT_LOF
◦ R175H -> MUTANT_LOF
• Auditoría: 8/8 pruebas superadas
Restricción: Exclusivo para TP53
humano


Impacto Científico


La simulación post-clásica de p53:


• emocratiza el acceso a análisis
mutacionales,
• permite screening previo antes de MD
clásica,
• reduce costos computacionales,
• abre una vía determinista para
investigación oncológica.


Enlace al Paper


Zenodo (DOI):
https://zenodo.org/records/21988399
Tipo: Simulación post-clásica de p53
Framework: Duquei ore v2.1.1


Enviar un mensaje a Copilot


Inicio


Descubrir


Biblioteca