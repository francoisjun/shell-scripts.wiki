# fphoto.sh

Este programa busca todos os arquivos .jpg e .jpeg no diretório corrente e faz uma cópia desses arquivos em subdiretórios na pasta $HOME/Imagens (ou $HOME/Pictures, o que existir nessa ordem. Caso não existam, será criado o $HOME/Imagens) no pardão YYYY/MM (ano/mês) com base na data de modificação.

## Uso
fphoto.sh [OPÇÔES]

## Opções
Tratamento do nome do arquivo:

* **-c**: Troca os espaços em branco do nome do arquivo por "_"
* **-l**: Converte o nome do arquivo para lowercase
* **-u**: Converte o nome do arquivo para UPPERCASE

Opções de arquivo e diretório

* **-m**: Move o arquivo original em vez de fazer uma cópia
* **-o <diretório>**: Informa o diretório onde as fotos serão salvas, caso queira mudar o padrão