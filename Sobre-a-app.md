# O que é a Recad Offline?

A Recad Offline é uma app desenvolvida para funcionar em regiões totalmente desprovidas de Internet.

# Identificação interna da app

- AppId: d7e50eb709e0
- Cor primária: #26a69a
- MetaAPI: https://meta-api.alpha.onyxapis.com/v1/data/83cc12a5fcc5/pt-br/

# Interface

Um mock visual da interface pode ser [obtido aqui](https://github.com/BRAConsultoria/RecadOffline-Doc/blob/master/recad-offline.pdf).
A logo da app pode ser [obtida aqui](https://github.com/BRAConsultoria/RecadOffline-Doc/blob/master/recad-offline.svg).

# Fluxo de funcionamento

Ao abrir a Recad Offline, esta se inicia e está pronta para receber cadastros sem qualquer tipo de autenticação. Todos os dados gerados são armazenados localmente no device para que posteriormente, sejam enviados para o serviço central. É ao tentar executar a sincronização que o prompt de login será requisitado.

# Inserindo uma pessoa

Ao se tentar inserir uma pessoa, a app verificará se o CPF informado já não está vinculado a alguma pessoa cujo cadastro tenha sido realizado através do device em questão, além de verificar se o CPF é válido.

Os dados básicos para inserir uma pessoa, são:

- Nome
- CPF
- Sexo
- Data de nascimento

Inserida a pessoa, o cadastro desta é aberto para complemento das informações, como por exemplo, inserir a foto do perfil da pessoa (hash wa9tia).

# Contatos

Nesta tela, o usuário poderá inserir, alterar ou remover os telefones e os emails da pessoa.

# Scanner

Na opção Scanner, o usuário pode fazer fotos da pessoa ou de documentos, gravar vídeos e também efetuar a leitura biométrica.

### Fotos

Na tab de fotos, os documentos classificam-se em:

> _Os hashes abaixo são provenientes da [MetaAPI](meta-api.alpha.onyxapis.com/v1/data/83cc12a5fcc5/pt-br/)_

* s4ljz9 -> Nome Civil
* cnbbg1 -> Nome Social
* me1zbp -> CPF
* kilwf3 -> Comprovante do Estado Civil
* cjiy3i -> Comprovante de Escolaridade
* j8rzfu -> Certidão de Nascimento
* b1f25k -> Certidão de Óbito
* wa9tia -> Foto do Perfil
* dhar00 -> Identidade
* ydog05 -> Carteira de Trabalho e Previdência Social
* uw7l3t -> Contrato de Trabalho
* rfgp1s -> Comprovante de Residência
* eoaedt -> Certidão de Tempo de Contribuição
* hg7h0v -> PIS/PASEP/NIT
* yfq7bg -> Declaração de União Estável
* b2j5qi -> Título de Eleitor
* eiq3g9 -> Registro Nacional de Estrangeiro
* zmspog -> Carteira Nacional de Habilitação
* sdh4ld -> Registro em Conselho de Classe
* tdlt8z -> Certificado de Reservista
* kneeio -> Termo de Guarda
* d1pnsj -> Termo de Curatela
* btvl1j -> Laudo Médico
* un8jiv -> Comprovante de Dependência Econômica
* i0k6d5 -> Comprovante de Rendimentos
* er0zqc -> Declaração de Lotação

### Vídeos

As opções de vídeos se dividem em:

* mw7ejh -> Prova de vida
* wxgu4d -> Outros

### Biometria

As opções de biometria se dividem em:

* me_d1 -> Dedo mínimo da mão esquerda
* me_d2 -> Dedo anelar da mão esquerda
* me_d3 -> Dedo médio da mão esquerda
* me_d4 -> Dedo indicador da mão esquerda
* me_d5 -> Dedo polegar da mão esquerda
* md_d1 -> Dedo mínimo da mão direita
* md_d2 -> Dedo anelar da mão direita
* md_d3 -> Dedo médio da mão direita
* md_d4 -> Dedo indicador da mão direita
* md_d5 -> Dedo polegar da mão direita

# Sexo

* hk855s -> Masculino
* u7yd58 -> Feminino
* ddcynm -> Outro

# Avaliação

As opções de avaliação, são:

* av_1 -> Estou totalmente insatisfeito
* av_2 -> Estou muito insatisfeito
* av_3 -> Estou insatisfeito
* av_4 -> Estou satisfeito
* av_5 -> Estou totalmente satisfeito

> Continue para [sincronizando um dispositivo](https://github.com/BRAConsultoria/RecadOffline-Doc/wiki/Sincroniza%C3%A7%C3%A3o).