O projeto final da disciplina deve ser um tutorial com alguma relação aos objetivos de aprendizagem da matéria:

- Formular soluções que satisfazem requisitos de hardware e software de projetos com FPGA-SoC (System-on-a-chip)
- Integrar em um protótipo solução para um sistema embarcado com requisitos de processamento e/ou tempo real via FPGA-SoC
- Interfacear diferentes módulos em um sistema embarcado (processadores, firmware e sistema operacional)

Alguns exemplos de áreas que podem ser atacadas:

1. Aceleração/ implementação de algum algorítimo em hardware
    - processamento de dados, FFT, compressão, criptografia, ...
    - HLD/ HLS/ OpenCL/ FPGA Amazon
1. Comparação de performance entre diferentes tecnologias  
    - SoC vs GPU vs FPGA vs uC
1. Sistema operacional 
    - Escalonador real time kernel linux, Android, RTOS embarcado

### Exemplos

- Periféricos FPGA-HPS
    - exe: usar o [LCD LT24](https://www.terasic.com.tw/cgi-bin/page/archive.pl?Language=English&CategoryNo=68&No=892) com o HPS
- Real Time Kernel
    - Comparar kernel vs kernel com real time
- Rodar Android na FPGA SoC
- Interface gráficas
- Melhoras energéticas no Linux embarcado
- Device driver
- Melhorar tempo de boot
- BanchMark Cortex A9 Cyclone
- Trabalhar com o NEON:
    - https://developer.arm.com/products/architecture/cpu-architecture/a-profile/docs/den0018/a
- Criar uma aplicação com HLS
- Placas:
  - raspberry
  - NVIDIA TK2
  - Arria 10 SoC
  - DE5a-NET-DDR4
  - Texas Instrument

## Rubrica

O tutorial deve ser de autoria do aluno e auto contido, publicado na wiki da disciplina. A rubrica é incremental, para tirar A precisa ter alcançado o B antes ...

- A 
  - É um tutorial de um tema novo
  - Possui um guia ao final do tutorial em como se aprofundar no tema
  - Possui claro quais são os pontos críticos, e o que fazer em caso de erro

- B
  - O tutorial é uma junção de outros tutoriais porém avança a onde os outros não foram
  - O tutorial mescla teoria e prática de maneira aprofundada, mas sem travar o fluxo do mesmo

- C
  - Tutorial é reproduzível (outra pessoa consegue seguir e chegar nos mesmos resultados)
  - O tutorial é uma junção de outros tutoriais ou derivação de um exemplo já existente
  - Possui um pouco de teoria, sem aprofundamento
  - Possui referências externas


