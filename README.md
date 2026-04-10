# Análise de Tráfego: TCP vs UDP com Wireshark 🌐

Este repositório documenta a captura e análise prática de pacotes da Camada de Transporte (Camada 4 do modelo OSI), com o objetivo de evidenciar as diferenças arquitetônicas e de comportamento entre os protocolos TCP e UDP em um ambiente real.

## 1. TCP (Transmission Control Protocol): Confiabilidade

![Handshake TCP](handshakeTCP.png)

A primeira etapa do laboratório consistiu na captura de tráfego web (HTTP) para observação do comportamento orientado à conexão do TCP.

**Observações Técnicas:**
* **Three-Way Handshake:** Foi possível observar claramente o processo de estabelecimento de conexão antes de qualquer troca de dados: `SYN` -> `SYN-ACK` -> `ACK`.
* **Controle de Estado:** O protocolo garante a entrega e a ordem dos pacotes através do rastreamento de *Sequence Numbers*.
* **Overhead:** Notou-se um cabeçalho mais robusto (mínimo de 20 bytes) e um atraso inicial para o envio do payload real (o `HTTP GET`), refletindo o custo da confiabilidade do protocolo.

## 2. UDP (User Datagram Protocol): Performance

![Pacotes UDP](PacotesUDP.png)

A segunda etapa focou na captura de tráfego de resolução de nomes (DNS na porta 53) utilizando a ferramenta `nslookup`.

**Observações Técnicas:**
* **Connectionless:** Diferente do TCP, não houve estabelecimento prévio de sessão. O pacote de *Query* (pergunta) foi enviado imediatamente, seguido pela *Response* (resposta).
* **Inspeção de Payload e Cabeçalho:** Ao isolar a camada de transporte, a captura demonstrou um segmento UDP com tamanho total (*Length*) de 51 bytes carregando um *Payload* (dados do DNS) de 43 bytes.
* **Baixo Overhead:** A diferença matemática (51 - 43) comprova na prática o tamanho fixo de exatos **8 bytes** do cabeçalho UDP, evidenciando sua arquitetura minimalista e focada em performance.

## 3. Conclusão
A análise de tráfego consolida a base teórica: o **TCP** investe tempo (latência) e tamanho de cabeçalho para garantir a integridade da comunicação, sendo essencial para dados críticos. Em contrapartida, o **UDP** abre mão de controles de estado e retransmissão para entregar dados com o menor overhead possível, sendo ideal para consultas rápidas e tráfego em tempo real.