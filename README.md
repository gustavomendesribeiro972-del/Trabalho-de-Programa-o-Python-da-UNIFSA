Este programa funciona para registrar e organizar informações sobre produtos, usando um dicionário (chamado produtos) para guardar tudo, com um ID numérico único para cada item.

Principais Funções do Programa:
  1. **O Menu Principal**

     -O sistema opera através de um Menu Principal interativo, que continua rodando até que você escolha a opção de Sair (0). Ele simplesmente lê a sua escolha e chama a função correspondente (Cadastro, Listagem, Atualização ou Exclusão).
     
  3. **Cadastro de Novo Produto (criar_produto)**

     -Essa função permite que você adicione novos produtos ao sistema.  

     -O que faz: Solicita o Nome, o Preço e a quantidade em Estoque do produto.

     -Segurança e Cuidado: Ele é atencioso ao garantir que o preço e o estoque digitados sejam números válidos e que não sejam negativos, avisando se você digitar algo incorreto e pedindo para tentar de novo.

    Resultado: Cada produto recebe um ID sequencial (começando em 1) e é guardado no "registro" principal.

  3. **Listagem de Produtos Cadastrados (listar_produtos)**

     -Essa é a função de "leitura" do catálogo.

     -O que faz: Mostra todos os produtos que já foram cadastrados.

     -Informações Exibidas: Para cada produto, ele exibe o Nome, o ID, o Preço (formatado com duas casas decimais, como moeda) e a quantidade em Estoque Atual.
  
    Observação: Se o catálogo estiver vazio, ele te avisa que "Nenhum produto foi cadastrado...".

  4. **Atualização de Informações do Produto (atualizar_produto)**

     -Essa função permite corrigir ou alterar dados de um produto que já existe.

     -O que faz: Primeiro, você informa o ID do produto que deseja modificar. Se o ID for encontrado, ele mostra as informações atuais do produto e te dá um menu de opções para escolher o que atualizar: o Nome, o Preço ou o Estoque.

     -Cuidado na Edição: Assim como no cadastro, ele verifica se o novo preço ou estoque que você digita é um número válido e não negativo, garantindo que as alterações sejam feitas corretamente.

  6. **Exclusão de Produto (deletar_produto)**

     -Essa função retira permanentemente um produto do sistema.

     -O que faz: Você informa o ID do produto que não quer mais manter no catálogo.

    Resultado: Se o ID existir, o produto é removido do sistema e o programa te informa qual produto foi excluído pelo seu nome.
