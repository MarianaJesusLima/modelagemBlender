# Lady Will

`PPC-CC: PUC Poços de Caldas - Ciência da Computação`

`Disciplina: Modelagem e Construção de Aplicações 3D`

`2026 - 2° Semestre`

## Integrantes

- Amanda Domingues Morais (AmandaDMorais02 - amanda.dgmorais@gmail.com)
- Mariana de Jesus Lima (MarianaJesusLima - mariana.jesus.llima@gmail.com)

## Professor

- Will Ricardo dos Santos Machado

## Descrição do Projeto

Este projeto consiste na aplicação de técnicas de **Captura de Movimento sem Marcadores (*Markerless Motion Capture*)** baseadas em Inteligência Artificial para animar um personagem 3D a partir de um vídeo 2D comum. 

O fluxo de trabalho (*pipeline*) envolveu a criação de um avatar 3D personalizado, a extração automatizada das articulações corporais com IA, rotação de cabeça e movimentos das mãos a partir de um vídeo de referência de dança (252 frames), e o pós-processamento no Blender — incluindo ocultação da armadura visual, iluminação, animação dinâmica de câmera e renderização final em vídeo.

## Ferramentas Tecnológicas Utilizadas

* **DeepMotion (Animate 3D):** Plataforma de captura de movimento via Inteligência Artificial utilizada para processar o vídeo 2D, realizar o rastreamento (*tracking*) de corpo inteiro, mãos e cabeça, e gerar a malha animada (*rigging* e *keyframes*) em formato `.glb`.
* **Avaturn:** Ferramenta utilizada para a criação e customização do modelo 3D humanoide (avatar) aplicado na animação.
* **Blender:** Software de computação gráfica 3D utilizado para importar o modelo animado em `.glb`, configurar a cena, ocultar os controladores do esqueleto (*armature*), animar o movimento de câmera ao longo da linha do tempo e renderizar a animação final em `.mp4` utilizando o motor **EEVEE**.
* **CapCut (Editor de vídeo)**: Utilizado para compor o vídeo final de demonstração em tela dividida (*split-screen*), sincronizando o vídeo de referência original com a renderização 3D gerada no Blender.


<BR/>
<i>*Os conteúdos a serem entregues são alinhados conforme solicitado pelo(a) professor(a) da disciplina.</i>

