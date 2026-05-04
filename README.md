# intertk.py
💻 intertk 98 - Guia de Instalação e Uso

O intertk é uma interface leve escrita em Python que simula o ambiente clássico do Windows 98. Ele utiliza a biblioteca Tkinter para renderizar o desktop, menu iniciar e ícones, permitindo abrir aplicativos reais do seu Linux diretamente pela interface.  
1. Requisitos do Sistema

Antes de rodar, é necessário garantir que o Python e o suporte ao Tkinter estejam instalados no seu sistema (essencial para distros como Debian, Ubuntu e Mint).

Instalação das dependências:

sudo apt update
sudo apt install python3 python3-tk -y

2. Como Rodar

Você pode rodar o script normalmente, mas para garantir que ele funcione de forma nativa em sistemas modernos com Wayland, use as variáveis de ambiente abaixo:

Comando para rodar no Wayland:

GDK_BACKEND=wayland python3 intertk.py

Comando padrão (X11):

python3 intertk.py

3. Funcionalidades do intertk

    Desktop Clássico: Fundo na cor verde-azulado (#008080) com ícones de sistema.  

    Menu Iniciar: Menu funcional com a faixa lateral azul clássica "Windows 98".  

    Lançador de Apps: O menu já vem pré-configurado para abrir o Terminal, Navegador, Editor de Texto e Calculadora.  

    Barra de Tarefas: Inclui o botão Iniciar e um relógio que atualiza em tempo real.

   Para transformar o intertk 98 em uma interface gráfica completa (Full UI) que substitua ambientes como o GNOME ou o KDE, ou que rode sobre um compositor como o Weston, você precisa tratar o script como o processo principal da sessão.

Aqui está o guia técnico de como elevar o intertk.py ao nível de um shell de sistema:
1. Preparação do Código para "Shell Mode"

Para que o intertk.py se comporte como uma interface real, ele precisa assumir o controle total da tela e não ser apenas uma janela móvel.

    Tela Cheia: Adicione self.root.attributes('-fullscreen', True) no __init__ para ocupar todo o monitor.  

    Remover Bordas: Use self.root.overrideredirect(True) para impedir que o gerenciador de janelas atual (como o Mutter ou KWin) coloque bordas ou barras de título na sua interface.  

2. Rodando sobre o Weston (Wayland)

O Weston é o compositor de referência do Wayland. Para rodar o intertk como a única interface dentro dele:

    Instale o Weston: sudo apt install weston.

    Inicie o Weston e chame o script dentro dele:

    weston --shell="desktop-shell.so" &
GDK_BACKEND=wayland python3 intertk.py

Isso fará com que o Python renderize a interface diretamente no protocolo Wayland, usando o backend GDK.  
3. Criando uma Sessão Própria (Substituindo o X11/GNOME)

Se você quer que o usuário escolha "intertk 98" na tela de login do Linux (GDM/SDDM), você deve criar um arquivo de sessão:

    Caminho: /usr/share/xsessions/intertk.desktop (para X11) ou /usr/share/wayland-sessions/intertk.desktop (para Wayland).

    Conteúdo:
    
 [Desktop Entry]
Name=intertk 98
Comment=Interface classica Windows 98
Exec=python3 /caminho/completo/para/intertk.py
Type=Application

4. Integração de Sistema (Full UI)

Para ser uma "Full UI", o script precisa interagir com o hardware e arquivos reais:  

    Gerenciador de Arquivos: Altere a função criar_icone para que, em vez de símbolos estáticos, ela use os.listdir('/home/usuario/Desktop') para criar ícones baseados nos arquivos reais da sua pasta.  

    Controle de Processos: O uso de subprocess.Popen já permite que a interface abra qualquer programa instalado no sistema (como gedit ou calc) em segundo plano, sem travar o desktop.  

    Papel de Parede: Se você tiver o arquivo images.png, pode usá-lo como fundo usando um tk.Label com uma imagem PhotoImage cobrindo todo o root.  

Comandos de Instalação Rápida

Para quem for baixar do seu GitHub, o "pack" essencial é:
Bash

# Instala o motor gráfico (Tkinter)
sudo apt install python3-tk -y

# Garante permissão de execução
chmod +x intertk.py

# Executa forçando o protocolo Wayland (essencial para performance moderna)
GDK_BACKEND=wayland python3 intertk.py
