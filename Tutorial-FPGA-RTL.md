Nessa primeira etapa do projeto iremos criar um hardware dedicado na FPGA para controlar os LEDs com base nos sinais de entradas dos botões. Iremos passar por todo o processo de desenvolvimento de um projeto em FPGA, desde sua criação até a validação no HW.

Para seguir esse tutorial, é necessário:

- Hardare: DE10-Standard e cabo USB
- Softwares: Quartus 18.01
- Documentos: DE10-Standard User Manual

## Criando o projeto

Primiero, devemos criar um novo projeto no Quartus. No quartus: **File** :arrow_right: **New Project Wizard**

- Directory, Name, Top-Level Entity
    - Escolha o destino como sendo seu repositório. nomeio o projeto como RTL-Blink-LED
- Project Type 
    - Empty Project
- Add Files
    - Não vamos adicionar nenhum arquivo por enquanto.
- Family, Device & Board Settings
    - Procure pela FPGA : 
        - Family : Cyclone V
        - Name : `5CSEBA6U23I7`
- Finalize o Wizard

> Usar como referência o documento: [My_First_Fpga.pdf]()

## Criando o topLevel

TopLevel é o nome do módulo mais superior em desenvolvimento [hierárquico](https://www.altera.com/support/support-resources/design-examples/design-software/vhdl/v_hier.html), nesse módulo os sinais da entidade (in/out,...) serão mapeados a pinos reais da FPGA.

No quartus : **File** :arrow_right:  **New** :arrow_right: **VHDL File**

- **File** :arrow_right: **save as** :arrow_right:  
     - name: `topLevel.vhd` :ok:
     
Inicialize o arquivo com o conteúdo a seguir :

``` vhd
library IEEE;
use IEEE.std_logic_1164.all;

entity topLevel is
    port (
        -- Gloabals
        fpga_clk_50        : in  std_logic;             -- clock.clk
		  
        -- I/Os
        fpga_led_pio       : out std_logic_vector(5 downto 0)

	);
end entity topLevel;

architecture rtl of topLevel is

-- signal
signal blink : std_logic := '0';

begin

  process(fpga_clk_50) 
      variable counter : integer range 0 to 25000000 := 0;
      begin
        if (rising_edge(fpga_clk_50)) then
                  if (counter < 10000000) then
                      counter := counter + 1;
                  else
                      blink <= not blink;
                      counter := 0;
                  end if;
        end if;
  end process;

  fpga_led_pio(0) <= blink;
  fpga_led_pio(1) <= blink;
  fpga_led_pio(2) <= blink;
  fpga_led_pio(3) <= blink;
  fpga_led_pio(4) <= blink;
  fpga_led_pio(5) <= blink;

```

## Configurando o topLevel

No Quartus devemos dizer qual entidade é a topLevel, como o VHDL não define uma padrão para isso, qualquer entidade pode ser configurada como top. No quartus : 

- **Project -> Set as Top-Level Entity**

Esse comando irá configurar o arquivo atual como sendo o topLevel do projeto. Note que o Quartus atribui ao topLevel o nome do arquivo, se por algum motivo (que acontece) o nome do arquivo não for igual ao da entidade isso não irá funcionar.

## Verificando 

Vamos verificar se está tudo certo por enquanto compilando realizando uma compilação completa no projeto. Para isso: **Processing -> Start Compilation**

> Aguarde !! as compilações podem demorar bastante tempo. Quanto mais complexo o projeto maior é o tempo de compilação.

### I/Os

Lembre que o topLevel é a entidade que será mapeada com o mundo externo, nesse caso os sinais: `fpga_clk_50`; `fpga_led_pio`; devem ser conectados aos pinos da FPGA que estão conectados nesses dispositivos (clock de 50 MHz; Quatro LEDs e Três Botões).

Note o erro que o Quartus gerou (**"Show Critical Warnings Messages"**):

```
Critical Warning (169085): No exact pin location assignment(s) for 8 pins of 8 total pins. For the list of pins please refer to the I/O Assignment Warnings table in the fitter report.
```

![Error](figs/Tutorial-FPGA-RTL:error.png)

Esse erro indica que do topLevel 8 sinais não foram mapeados para os pinos correspondentes. 

### Pin Assigment 

Devemos indicar para o Quartus quais são os pinos e qual padrão de sinal ele deve utilizar para cada um dos sinais definidos na entidade do topLevel. 

#### LEDs

No manual da placa ~página 26~, temos as definições de como os pinos da FPGA foram utilizados na placa:

![LEDs](figs/Tutorial-FPGA-RTL:pins.png)

Essa tabela define o sinal (que você pode dar qualquer nome), o pino na FPGA na qual está conectado, uma breve descrição e o nível elétrico de sinal na qual o pino deve ser configurado. Note que a placa DE10-nano possui 6 LEDs conectados a FPGA.

#### Clocks

Também temos a definição do clock (sec. 3.1, manual do kit):

![Clock](figs/Tutorial-FPGA-RTL:clock.png)

Note que existem 5 diferentes clocks que podem ser utilizado, os FPGA_CLKx_50 são clocks de 50Mhz conectados a FPGA e os HPS_CLKx_25 são sinais de clocks conectados exclusivamente ao ARM (HPS). Como estamos desenvolvendo na FPGA e não temos ainda nenhum requisito de performance, podemos escolher qualquer clock FPGA_CLKx_50. 

> Vamos usar (escolhido aleatório) o Clock 1.

! Tenha em mente que a FPGA trabalha com diferentes domínios de clock, quando o projeto possui temporarização crítica, essa escolha não pode ser casual.

#### Inserindo no Quartus

Agora que temos os pinos referentes aos sinais da FPGA, devemos inserir essa informação no Quartus. Existem duas maneiras de fazermos isso:

1. Pin Planner
     - Forma gráfica e interativa
1. Assigments Editor
     - Maneira mais completa e com maior flexibilidade

Iremos utilizar a princípio o Pin Planner para inserir esses pinos, para isso: `Assignments` :arrow_right:  `Pin Planner`. 

A interface do Pin Planner exibe os pinos/ bancos disponíveis da FPGA para serem alocados aos sinais do topLevel. Note que a coluna **Fitter Location** já possui pinos alocados aos sinais, isso foi gerado automaticamente pelo Quartus na etapa de **Filter**, porém eles não correspondem aos pinos reais que desejamos utilizar.

Edite a coluna **Location** utilizando como referência a tabela anterior. Note que o I/O Standard já reflete o definido no manual é o **3.3V CMOS** é o padrão dessa FPGA é **2.5V**. Você deve alterar essa coluna de **2.5V CMOS (Default)** para **3.3V LVCMOS** indicando que o valor foi definido manualmente.

> LVCMOS : Low Voltage CMOS

Normalmente atribuímos a FPGA uma flexibilidade lógica, mas note a flexibilidade que ela possui quanto a definição de nível de sinal de cada pino. Isso permite ao desenvolvedor de hardware inúmeras opções de uso e de novas configurações. 

![Pin Planner](figs/tutorial-hello-qsys-pinplanner.png)

Feche a ferramenta e abra o **Assignment Editor**: **Assignments -> Assignments Editor**. Note que as mesmas informações inseridas anteriormente estão nesse editor. Na verdade, todas as configurações da FPGA são exibidas no Assignments Editor e apenas algumas no Pin Planner. 

> Recompile o projeto e note que não temos mais o erro referente a alocação dos pinos.

![Pin Planner](figs/tutorial-hello-qsys-assignment.png)

## Timing Requirements not met

Note que após compilar o projeto ainda possuímos um erro critico : 

```
Critical Warning (332012): Synopsys Design Constraints File file not found: 'Nios-Blink-LED.sdc'. A Synopsys Design Constraints File is required by the TimeQuest Timing Analyzer to get proper timing constraints. Without it, the Compiler will not properly optimize the design.

Critical Warning (332148): Timing requirements not met
	Info (11105): For recommendations on closing timing, run Report Timing Closure Recommendations in the TimeQuest Timing Analyzer.
```

Esse erro é referente a não termos indicado para o Quartus qual a frequência de operação do nosso sistema. Como a frequência não está definida a etapa de Fitter e  Assembler não consegue otimizar o projeto corretamente, resultando nesse erro.

> o Assembler aqui é diferente do assembler de um programa. De uma olhada nessa [ref](https://people.ece.cornell.edu/land/courses/ece5760/Quartus/Quartus_compile.html).

### Synopsys Design Constraints File

Devemos adicionar um novo arquivo ao projeto que irá indicar para a ferramenta quais são as condições de contorno do projeto. Para isso: **File -> New File -> Synopsys Design Constraints File -> Save As** :

- `NIOS-Blink-LED.sdc`

Adicione no arquivo o seguinte conteúdo :

```
# 50MHz board input clock
create_clock -period 20 [get_ports fpga_clk_50]

# Automatically apply a generate clock on the output of phase-locked loops (PLLs) 
derive_pll_clocks
```

Essas linhas indicam  para a ferramenta que o sinal `fpga_clk_50` é um sinal de clock com frequência 50MHz (20 ns de período) e é para a inferir outros clocks automáticos (caso um PLL seja utilizado).

1^: https://www.altera.com/support/support-resources/design-examples/design-software/timinganalyzer/exm-tq-basic-sdc-template.html

> Recompile o projeto e note que esse alerta some.

### RTL Viewer 

RTL Viewer é uma maneira gráfica de verificar se o código em HDL foi interpretado corretamente pela ferramenta, e uma ótima maneira de verificar se a descrição do hardware está correta. Para isso vá em : **Tools -> NetList Viewers -> RTL Viewer**.

![RTL](figs/tutorial-hello-qsys-rtl-hw.png)

## Gravando

Conecte a FPGA no Host via o conector USB Blaster

Com o projeto compilando o Quartus gera um arquivo binário na pasta output_files com extensão `*.sof` . Esse arquivo é o que será carregado na FPGA para executar o projeto. Para isso abra : **Tools -> Programmmer**.

Nessa etapa você deve clicar em Auto Detect, essa etapa irá ler via JTAG todos os dispositivos que estão conectados no **JTAG chain**, você irá notar que irão aparecer dois dispositivos:

- SOCVHPS: ARM Cortex A7
- 5CSEBA6U23: FPGA

> Talvez seja necessário configurar o Linux para reconhecer o JTAG, siga os passos em: [Configurando USB Blaster Linux](https://github.com/Insper/EmbarcadosAvancados/wiki/Configurando-USB-Blaster-Linux).

![](figs/tutorial-hello-qsys-programming.png)

# Entrega 1

Siga para a [Entrega 1](https://github.com/Insper/EmbarcadosAvancados/wiki/Entrega---1)
