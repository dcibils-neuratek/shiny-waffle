# Tropa: tesis v0

Ganado tokenizado, desde Uruguay. 10 tokens por animal, unos US$ 100 cada uno. Cuando el animal se vende, el neto se reparte entre los tokens.

Maqueta: https://claude.ai/artifact/2TJGZ92RVaAxxmwQpmKCeo (privada)

> Las normas citadas salen de resúmenes de búsqueda, no del texto oficial: los sitios de IMPO, BCU y los estudios estaban bloqueados desde donde se hizo este trabajo. Nada de esto reemplaza un dictamen.

## La posición

El token es la parte fácil. El negocio es probar que la vaca existe.

En 2025 cayeron Conexión Ganadera, República Ganadera y Grupo Larrarte. Faltaban animales: 7.316 cabezas según el SNIG en marzo de 2025 en un caso [1], 13.445 según Fiscalía en Larrarte [1]. Según la cobertura, los registros se apoyaban en declaraciones de la propia empresa. Dos consecuencias:

- **Un token sobre un registro que carga la misma empresa no arregla nada.** Es la misma estafa con mejor UX. La separación entre quien vende, quien es dueño, quien cuida y quien cuenta es el producto.
- **El inversor local está quemado.** La confianza es el costo de adquisición. También es el moat: el que resuelva la prueba primero se queda con la categoría.

## Marco legal

| Pieza | Qué dice | Qué implica |
|---|---|---|
| Ley 20.345 (2024) | Reforma la ley de mercado de valores y crea los valores escriturales de registro descentralizado [2] | El token tiene figura legal propia |
| Ley 18.627, mercado de valores | Oferta pública bajo control del BCU | Ofrecerle esto al público es ofrecer un valor |
| Circular 2507 (julio 2026), PSAV | Regula exchanges y custodia cripto. Dentons indica que excluye la actividad con valores de registro descentralizado [3] | La licencia PSAV probablemente no es la nuestra |
| Fideicomiso financiero simplificado | Emisiones de hasta 100 M de UI según prensa de 2025 [4] | Candidato principal |
| Fideicomiso por plataforma de financiamiento colectivo | Ya hubo una primera emisión, en Crowder [5] | El piloto más rápido, con topes por inversor |
| Ley 20.446, art. 693 (diciembre 2025) | Modifica la carta orgánica del BCU: controla a quien capta plata del público sin emitir valores, incluidos los patrimonios de afectación [6] | La respuesta al fraude ganadero, aprobada. Cierra el atajo del contrato de capitalización |
| Comunicación BCU 2026/116 (junio 2026) | Declaración jurada ante la SSF antes de empezar a captar [6] | Consultar si aplica también cuando la emisión es de valores |

**Cómo encajan.** Después del colapso de enero de 2025, la Ley 20.446 cerró el vacío: con o sin emisión de valores, captar del público queda bajo el BCU. La Ley 20.345, anterior, dio la figura del token. No hay una norma específica de "ganado tokenizado", y no hace falta: hay figura, régimen de oferta y supervisor.

**Qué se puede decir en público.** "Diseñado bajo la Ley 20.345, inscripción pendiente". No "regulado por el BCU" hasta tener la inscripción. En 2025 el BCU le ordenó a Fondo Ganadero Pampas frenar su publicidad y sacar la palabra "fondo" [7].

**"Cualquier persona del mundo"** no sale gratis. Cada país tiene su régimen de oferta de valores. Estados Unidos queda afuera al principio. Después, país por país.

## Los números

Supuestos propios, salvo precios y la parte del productor. Ternero de 240 kg, sale con 505 kg a los 18 meses, rendimiento 54%, gordo a US$ 5,60 en 4ª balanza y ternero a US$ 4,22 [8]. Gastos de venta 2,5%. Tropa cobra 3% al entrar, 2% por año de gestión y 20% de la ganancia.

**Productor al 20% de los kilos ganados.** Definido el 25 de diciembre de 2026. Falta confirmarlo con un productor que lo firme.

| Parte del productor | Cobra el productor, por animal | Retorno del inversor, por año | Ingreso de Tropa, por animal |
|---|---|---|---|
| **20% (modelo)** | US$ 160 | 13,3% | US$ 114 |
| 25% | US$ 200 | 11,4% | US$ 106 |
| 30% | US$ 240 | 9,4% | US$ 98 |
| 35% | US$ 280 | 7,5% | US$ 90 |
| 40% | US$ 321 | 5,5% | US$ 82 |
| 45% | US$ 361 | 3,6% | US$ 74 |

Con el productor al 20%, según el precio del gordo:

| Gordo, por kg | De US$ 5.000 vuelven | Por año |
|---|---|---|
| US$ 4,20 (−25%) | 4.710 | −3,9% |
| US$ 5,00 | 5.490 | 6,4% |
| US$ 5,60 (hoy) | 6.030 | 13,3% |
| US$ 6,20 | 6.570 | 19,9% |
| US$ 7,00 (+25%) | 7.280 | 28,5% |

- **El contrato con el productor define si hay empresa.** Cada 5 puntos que se lleva le sacan unos 2 puntos por año al inversor.
- **US$ 160 por animal son unos US$ 9 por mes.** Con eso el productor paga pasto, sanidad y trabajo. Si no le cierra, el modelo no existe.
- **Se empata con el gordo a US$ 4,46**, 20% abajo de hoy.
- **Tropa con volumen:** 10.000 animales vendidos por año son unos US$ 1,1 millones, antes de costos fijos.
- **La mortandad no está descontada.** Cada 1% de animales que se pierden baja el retorno unos 0,7 puntos por año.

La línea con más leverage: vender la capa de prueba (conciliación, conteo, registro) a bancos que prestan con ganado en garantía. En el caso Pasfer había 49 vacas de 3.740 prendadas al BROU [1].

## Diseño del token

- **1 token = 1/10 de una caravana.** Simple de explicar y de auditar.
- **Mortandad y robo se cubren por lote**, no por animal. Si no, una muerte es pérdida total para diez personas.
- **Sin mercado secundario en la v1.** Un mercado entre usuarios necesita su propia habilitación, y 10 tokens por animal no hacen liquidez. "Tan fácil como Bitcoin" vale para comprar y ver, no para salir. Hay que decirlo antes de cobrar.
- **Sin renta fija, nunca.** Prometerla convierte el producto en un depósito.
- **La emisión se frena sola** si tokens y animales vivos no coinciden.

- **La blockchain protege el registro, no al animal ni a la cuenta del usuario.** Red sin elegir. Al ser un valor, el emisor necesita poder reponer tokens por pérdida de acceso u orden judicial; esa facultad se declara y cada uso queda registrado.

## Riesgos, por orden

1. Unit economics: el productor no acepta 20%.
2. Acceso a datos del SNIG. El portal funciona con usuario y clave del titular del DICOSE; no encontré API ni consulta pública por caravana. Con el fideicomiso como titular se resuelve lo propio. Mostrarlo en vivo a terceros requiere acuerdo con el MGAP.
3. Tiempo y costo de estructurar con fiduciario y BCU.
4. Reputación de la categoría.
5. Competencia: BitCow, de la argentina Openbit, declaraba 1.800 cabezas tokenizadas en notas de hace varios años y planes para Uruguay. Estado actual sin confirmar.

## Próximos pasos

1. Dictamen con dos preguntas: ¿simplificado o plataforma?, ¿hace falta además licencia PSAV?
2. Tres productores: qué porcentaje firman a 18 meses, con conteo de terceros.
3. Una fiduciaria dispuesta a ser titular del ganado.
4. Reunión con el nodo de innovación del BCU, con la maqueta en la mano.
5. Marca Tropa en DNPI, y dominios. **Sin verificar.**
6. Piloto cerrado: 100 animales, un campo, unos US$ 100.000.

## Fuentes

1. [El Observador](https://www.elobservador.com.uy/nacional/mgap-descubrio-que-empresa-vinculada-conexion-ganadera-no-tiene-el-ganado-que-puso-como-garantia-al-brou-n5990060), [la diaria](https://ladiaria.com.uy/justicia/articulo/2025/4/los-detalles-de-la-maniobra-por-la-que-fue-imputado-jairo-larrarte-y-como-utilizaba-el-dinero-de-los-inversores/), [auditoría del MGAP](https://gmgalliance.com/auditoria-del-mgap-revela-deficit-masivo-de-ganado-en-empresa-vinculada-a-conexion-ganadera/)
2. [IMPO, Ley 20.345](https://www.impo.com.uy/bases/leyes-originales/20345-2024/3), [Ferrere](https://www.ferrere.com/en/news/ley-de-regulacion-de-activos-virtuales/), [Guyer & Regules](https://www.guyer.com.uy/informes-&-noticias/proveedores-de-servicios-de-activos-virtuales-se-aprueba-proyecto-de-ley-en-uruguay)
3. [Dentons, julio 2026](https://www.dentons.com/es/insights/articles/2026/july/29/uruguay-ya-tiene-regulacion-definitiva-para-los-proveedores-de-servicios-de-activos-virtuales)
4. [El Observador, instrumentos del BCU](https://www.elobservador.com.uy/economia-y-empresas/ahorro-publico-los-instrumentos-financiamiento-empresas-que-el-bcu-quiere-impulsar-n6013026)
5. [Búsqueda, primer fideicomiso en plataforma](https://www.busqueda.com.uy/b-content/finanzas-colectivas-primer-fideicomiso-financiero-emitido-plataforma-digital-uruguaya-n5407893)
6. [IMPO, Ley 20.446 art. 693](https://www.impo.com.uy/bases/leyes-originales/20446-2025/693), [BCU, comunicación 2026/116](https://www.bcu.gub.uy/Comunicados/seggco26116.pdf), [Guyer & Regules](https://www.guyer.com.uy/informes-&-noticias/bcu-publica-declaracion-jurada-para-operaciones-financieras-con-captacion-de-recursos-del-publico)
7. [El Observador, publicidad](https://www.elobservador.com.uy/economia-y-empresas/bcu-instruyo-empresa-inversion-ganadera-dejar-hacer-publicidad-n5985659)
8. [El Observador, mercado de diciembre 2026](https://www.elobservador.com.uy/agro/estabilizacion-del-precio-el-ganado-gordo-las-claves-del-mercado-el-cierre-del-ano-n6067673)
