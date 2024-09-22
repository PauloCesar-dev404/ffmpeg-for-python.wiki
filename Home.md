## ffmpeg-for-python 

**ffmpeg-for-python** é um *wrapper* para o binário **FFmpeg**, que facilita o uso do FFmpeg diretamente em Python. O principal objetivo é a **praticidade**

### Principais Benefícios:
- **Automatização**: Execute comandos FFmpeg diretamente no Python sem precisar interagir com o terminal.
- **Simplicidade**: Crie e execute comandos FFmpeg com métodos e propriedades Python intuitivos.
- **Controle Total**: Customize os argumentos e as opções de execução de acordo com suas necessidades.
- **Sobrescrita Automática**: Controle facilmente a sobrescrita de arquivos de saída com a opção `overwrite_output`.

### Instalação:

Instale o pacote via **pip**:

```bash
pip install ffmpeg-for-python
```

### Funcionalidades:
- **Input e Output**: Defina os arquivos de entrada e saída.
- **Resolução de Erros**: Captura e manipulação de erros do FFmpeg em tempo real.
- **Configurações Customizáveis**: Permite o uso de argumentos personalizados de FFmpeg.


---
### Exemplo de Uso:

```python
from ffmpeg_for_python import FFmpeg

ffmpeg = FFmpeg()
for lines in ffmpeg.overwrite_output.input('input.mp4').output('output.mp4').run():
  print(lines)
```






---
