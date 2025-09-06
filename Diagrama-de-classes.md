<img width="458" height="461" alt="image" src="https://github.com/user-attachments/assets/24a14782-3de1-4f75-a36f-3a77c558c3c1" />





<h2>O diagrama de classes representa a modelagem do sistema de urna eletrônica, dividido entre UEg (Unidade de Gerenciamento) e UEv (Unidade de Votação). Ele foi construído a partir dos requisitos.</h2>

<br>

<h2>Classe Eleitor</h2>

Atributos: nome, numero_doc, foto, zona_eleitoral, seçao.

Representa os dados cadastrais básicos de um eleitor, necessários para autenticação no momento da votação.


<h2>Classe Voto</h2>

Atributos: id, tipo, data_hora.

Guarda cada voto individualmente, permitindo diferenciar votos válidos, brancos e nulos através do atributo tipo.

A UEv realiza o registro dos votos.


<h2>Classe Eleição</h2>

Atributos: id, data_inicio, data_fim, status.

Gerencia uma eleição, que pode ser aberta, pausada ou encerrada.

Está associada a até 8 cargos.

Métodos como abrir(), encerrar() e pausar() controlam seu estado.


<h2>Classe Cargo</h2>

Atributos: id, cargo.

Representa cada cargo disponível em uma eleição.

Um cargo pode ter vários candidatos concorrendo.


<h2>Classe Candidato</h2>

Atributos: nome, foto, apelido, número.

Cada candidato concorre a um único cargo.

O método registrarCandidatura(cargo) representa a ação de associar o candidato ao cargo correspondente.



<h2>Classe UEv</h2>

Atributos: id, zonaEleitoral, seção, eleitoresVinculados.

Faz a coleta dos votos.

Métodos:

autenticarEleitor() → valida se o eleitor pode votar.

votar() → registra o voto do eleitor.

enviarParaUEg() → envia os resultados apurados para a UEg.

Está ligada a UEg, que faz sua gestão.


<h2>Classe UEg </h2>

Atributos: id, regiao.

Responsável pela administração de até 100 UEv.

Métodos principais:

validarUEv() → confirma as urnas vinculadas.

computarVotos() → recebe e processa votos enviados pelas UEv.

gerarListas() → distribui listas de eleitores e candidatos para as urnas.
