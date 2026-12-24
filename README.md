# Vigenère Cipher

Projeto 1 de Segurança Computacional, disciplina ofertada na Universidade de Brasília (UnB) no semestre de 2.2022.

## Instalação

Requer Python 3 e a biblioteca Enchant com os dicionários de inglês e português. No Debian/Ubuntu:

```bash
sudo apt install libenchant-2-2 hunspell-en-us hunspell-pt-br
python3 -m venv .venv
source .venv/bin/activate   # Windows: .venv\Scripts\activate
pip install -r requirements.txt
```

## Instruções de uso

O programa funciona a base de comandos passados na linha de comandos, com run.py sendo o arquivo principal.

São oferecidas 3 funcionalidades: usar a cifra de Vigenère para encriptar uma mensagem com uma chave; decriptá-la com uma chave; e quebrar a cifra, sem a necessidade de chave, usando a frequência de palavras após descobrir possíveis tamanhos de chave através do método de Kasiski. O método de frequência de palavras aceita 2 idiomas: inglês americano e português brasileiro.

Em caso de dúvida de quais argumentos são aceitos, execute o comando:

```console
cd src
python3 run.py -h
```

Exemplos:

```bash
python3 run.py -c ../files/en_example-DEARLIFE.txt -k CHAVE   # cifrar
python3 run.py -b ../files/desafio1.txt -l en-us -v           # quebrar a cifra em inglês
python3 run.py -b ../files/desafio2.txt -l pt-br -v           # quebrar a cifra em português
```

## Arquivos de teste

A pasta files tem diferentes arquivos que podem ser usados para testar o programa.

## Detalhes de implementação

A implementação detalhada pode ser lida no arquivo T1-SC-2022.2.pdf.

---

> **Sobre esta versão:** o projeto original foi feito sem IA. Em 24/12/2026, o repositório foi revitalizado com auxílio de IA (Claude). [Ver a versão original](https://github.com/ciriatico/Vigenere-Cipher/tree/v1.0.0).
>
> O que a IA fez:
> - Atualizou as dependências, que não instalavam mais em Python recente, e documentou os dicionários necessários.
> - Corrigiu um erro ao usar `-b` com `-o` e `-v` juntos.
