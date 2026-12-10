# Checklist de veículos Ana-Log

## Arquivos do projeto

- `index.html`: formulário de checklist do motorista.
- `admin.html`: painel do gestor, com cadastro da frota, manutenção e alertas.
- `Code.gs`: API do Apps Script ligada à planilha.

## Importar ordem de serviço de troca de óleo

No painel, a ação **PDF Óleo** na linha do veículo abre a tela de custos e manutenção para selecionar o PDF. O sistema tenta preencher placa, data do serviço, oficina, itens pagos, valor total a pagar, KM do serviço e KM da próxima revisão. Confira os campos antes de salvar.

As trocas de óleo são salvas na categoria própria **Troca de Óleo**, separada de manutenção preventiva e corretiva. Em **Relatórios**, filtre por categoria, placa, descrição ou oficina e exporte em CSV os registros filtrados de manutenção e troca de pneus. Registros antigos cuja descrição mencione óleo também são exibidos na categoria **Troca de Óleo**.

Ao salvar uma troca de óleo com KM da próxima revisão, o Apps Script registra a manutenção e atualiza o alerta de próxima troca do veículo. O novo KM precisa ser maior que o KM atual do veículo e o KM do serviço.

O PDF é lido no navegador para preencher o formulário; o arquivo original não é armazenado no Drive. PDFs digitalizados como imagem, sem texto selecionável, precisam de preenchimento manual. O limite de leitura é 20 MB e 20 páginas.

## Publicação

O backend do Apps Script está publicado na versão 20 e mantém o mesmo endereço `/exec`. O painel público é servido pelo GitHub Pages; ao enviar novas alterações do `admin.html` para o repositório, aguarde alguns minutos para o site atualizar.

Não é necessário criar abas nem alterar os registros existentes da planilha.
