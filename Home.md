# Modelagem de Sistema de Elevadores

## Descrição

O projeto consiste na modelagem e desenvolvimento de um novo sistema para o controle de elevadores em uma rede de hotéis. O sistema deverá permitir a administração, monitoramento e operação de múltiplos elevadores de forma segura, automatizada e configurável, considerando diferentes tamanhos de edifícios e níveis de acesso.

## Funcionalidades

1. Sala de Comando

    - Responsável pelo controle centralizado dos elevadores

    - Permite configurar e monitorar os andares atendidos por cada elevador 

    - Apresenta o registro de todas as ações em logs

2. Controle de Acesso

    - O acesso ao sistema é individualizado

    - Existência do usuário master, que cadastra e gerencia demais usuários, definindo níveis de autorização 

    - O sistema deve apresentar data e hora do último login do usuário controlador

3. Operação dos Elevadores

    - A chamada dos elevadores ocorre através de botoeiras externas

    - Dentro do elevador deve ter uma tela que exibe o andar atual e os próximos andares de parada

    - No exterior do elevador deve ter indicadores do sentido do elevador e andar atual

4. Configuração de Unidades

    - Cada hotel pode ter diferentes quantidades de elevadores

    - Hotéis com mais de 20 andares devem dividir o serviço entre grupos de elevadores

        - Exemplo: elevadores A e B atendem do 1° ao 10° andar, enquanto C e D atendem do 11° ao 20°

    - Elevadores devem atender a no máximo 12 andares

5. Andares VIP e Reconhecimento Facial

    - É preciso o reconhecimento facial do usuário para acessar andares VIP

    - Hóspedes autorizados são cadastrados no check-in

6. Situações de Emergência 

    - Em caso de incêndio, todos os elevadores devem ir automaticamente para o térreo e abrir as portas

    - Em outras emergências, o elevador deve ir até o andar mais próximo, abrir as portas e aguardar até que todos os saiam antes de permanecer parado

7. Controle de Peso

    - Cada elevador deve ter um limite máximo de peso

    - Se esse limite for excedido, o sistema deve emitir um alerta sonoro e visual, bloqueando o funcionamento até que o peso seja normalizado

## Requisitos

<img width="853" height="777" alt="image" src="https://github.com/user-attachments/assets/0aed49fd-cfb1-452e-a678-11bb05d77e1b" />
