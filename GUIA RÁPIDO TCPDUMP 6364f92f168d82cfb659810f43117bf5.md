# GUIA RÁPIDO TCPDUMP

# Tcpdump

O Tcpdump é uma ferramenta de linha de comando usada para capturar o tráfego de uma rede. Essa
ferramenta é útil quando você deseja analisar capturas de rede diretamente na
linha de comando. Basicamente, ela pode realizar a maior parte do trabalho do Wireshark.

- [Folha de referência do Tcpdump (exemplos básicos e avançados)](https://howtouselinux.com/post/tcpdump-cheat-sheet)

# Opções

A seguir estão algumas das opções que prefiro ao usar `o tcpdump` no meu
dia a dia.

OPÇÕES DO tcpdump

```bash
Flag	O que faz
-i any	Escuta em todas as interfaces
-i virbr0	Escuta numa interface específica (ex: virbr0)
-D	Lista as interfaces disponíveis
-n	Não resolve nomes de host (mostra os IPs crus)
-nn	Não resolve nomes de host nem de porta (IP e número da porta crus)
-q	Saída curta (quiet), com menos informação
-t	Não imprime timestamp em cada linha
-tttt	Timestamp no formato mais legível pra humano
-X	Mostra o conteúdo do pacote em HEX e ASCII
-XX	Igual ao -X, mas inclui o cabeçalho Ethernet
-v, -vv, -vvv	Aumenta o nível de detalhe (mais verboso a cada v)
-c	Captura só um número X de pacotes e para
-s	Define o snaplength (tamanho da captura em bytes). Use -s0 pra pegar tudo
-S	Imprime os números de sequência absolutos
-e	Mostra também o cabeçalho Ethernet
-E	Descriptografa tráfego IPSEC fornecendo uma chave
```

### Expressões

`O tcpdump` nos permite usar expressões para que possamos refinar nossa busca e obter
exatamente o que estamos procurando.

Existem três tipos de expressão: `type`, `dir` e `proto`

- As opções de tipo são: `host`,`net` e `port`
- As opções de direção são: `src` e `dst`
- Protocolo: `tcp`,`udp`,`icmp`,`ah` etc.

### Exemplos

1. Comunicação básica para ver o que acontece na rede
    
    ```
     $ tcpdump -i any
    ```
    
2. Monitorar uma interface específica
    
    ```
     $ tcpdump -i virbr0
    ```
    
3. Visualização da saída bruta com saída detalhada, sem resolução de host/porta, número de sequência absoluto e
carimbos de data/hora legíveis por humanos.
    
    ```
     $ tcpdump -ttttnnvvS
    ```
    
4. Localizar tráfego por IP
    
    ```
     $ tcpdump host 192.168.122.131
    ```
    
5. Visualização de pacotes com saída em HEX
    
    ```
     $ tcpdump -nnvXSs 0 -c1 icmp
    ```
    
6. Filtragem por origem e destino
    
    ```
     $ tcpdump src 192.168.122.131
     $ tcpdump dst 192.168.122.14
    ```
    
7. Localização de pacotes por rede
    
    ```
     $ tcpdump net 192.168.122.0/24
    ```
    
8. Exibir tráfego relacionado a uma porta específica
    
    ```
     $ tcpdump port 3389
    ```
    
9. Mostrar tráfego de um protocolo
    
    ```
     $ tcpdump icmp
    ```
    
10. Mostrar apenas o tráfego IPv6
    
    ```
    $ tcpdump ip6
    ```
    
11. Localizar tráfego usando intervalos de portas
    
    ```
    $ tcpdump portrange 21-25
    ```
    
12. Localizar tráfego com base no tamanho do pacote
    
    ```
    $ tcpdump less 32
    
    $ tcpdump greater 32
    
    $ tcpdump <= 102
    ```
    
13. Gravar capturas em um arquivo
    
    ```
    $ tcpdump port 80 -w output
    ```
    
14. Ler arquivos pcap
    
    ```
    $ tcpdump -r output.pcap
    ```
    

### Mais exemplos

1. Combinação de opções
    - AND: `and` ou `&&`
    - OU: `ou` ou `||`
    - EXCEPT: `não` ou `!`
    
    ```
    $ tcpdump -nnvvS src 192.168.122.1 and dst port 4444
    ```
    
2. Agrupamento complexo e caracteres especiais
Para agrupamentos complexos, usamos `()` para especificar nossas opções
    
    ```
    $ tcpdump 'src 192.168.122.84 and (dst port 4444 or 22)'
    ```
    
3. Isolando sinalizadores TCP específicos. O filtro `tcp[13]` analisa o deslocamento 13 no `cabeçalho TCP`; portanto, o número
representa a localização dentro do byte, enquanto o `!=0` significa que o sinalizador
está definido como 1.
    
    Mostrar todos os pacotes URGENT (URG)
    
    ```
     $ tcpdump 'tcp[13] & 32!=0'
    ```
    
    Mostrar todos os pacotes ACKNOWLEDGE (ACK)
    
    ```
     $ tcpdump 'tcp[13] & 16!=0'
    ```
    
    Mostrar todos os pacotes PUSH (PSH)
    
    ```
     $ tcpdump 'tcp[13] & 8!=0'
    ```
    
    Mostrar todos os pacotes RESET (RST)
    
    ```
     $ tcpdump 'tcp[13] & 4!=0'
    ```
    
    Mostrar todos os pacotes SYNCHRONIZE (SYN)
    
    ```
     $ tcpdump 'tcp[13] & 2!=0'
    ```
    
    Mostrar todos os pacotes FINISH (FIN)
    
    ```
     $ tcpdump 'tcp[13] & 1!=0'
    ```
    
    Mostrar todos os pacotes de SINCRONIZAÇÃO/CONFIRMAÇÃO (SYNACK)
    
    ```
     $ tcpdump 'tcp[13]=18'
    ```
    
    Como alternativa, também poderíamos usar a sintaxe `tcpflags` 
    
    ```
     $ tcpdump 'tcp[tcpflags] == tcp-syn'
     $ tcpdump 'tcp[tcpflags] == tcp-rst'
     $ tcpdump 'tcp[tcpflags] == tcp-fin'
    ```
    
4. Identificação de pacotes malformados/maliciosos.
    - Não deveria haver pacotes com os sinalizadores rst e syn ao mesmo tempo.
        
        ```
           $ tcpdump 'tcp[13] = 6'
        ```
        
    - Encontrar solicitações GET HTTP em texto simples
        
        ```
           $ tcpdump 'tcp[32:4] = 0x47455420'
        ```
        
    - Encontrar conexões SSH em qualquer porta por meio do texto do banner
        
        ```
           $ # tcpdump 'tcp[(tcp[12]>>2):4] = 0x5353482D'
        ```