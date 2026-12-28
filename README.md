# SEIVA: downloads

Aqui ficam só o programa e as novidades de cada versão do SEIVA, para Windows 10 e 11 e para Android 8 ou mais novo, ambos de 64 bits.

**[Baixar a versão mais recente](https://github.com/scfelipe/seiva-downloads/releases/latest)**

- **No PC:** escolha `SEIVA.exe`.
- **No Android:** escolha o arquivo que termina em `.apk`.
- O arquivo `atualizacao.json` é usado pelo próprio SEIVA. Você não precisa baixá-lo.

Baixe sempre por esta página. Não instale um arquivo repassado por mensagem ou por outro site.

## Por que aparece um aviso de segurança?

O SEIVA é novo, pouco baixado e não vem de uma loja. O programa do PC também não tem a assinatura digital que o Windows reconhece. Por isso, o Windows e o Android avisam que não o conhecem. Isso é diferente de encontrar um vírus.

### No Windows

1. Se o navegador disser que o arquivo não é baixado com frequência, abra as opções do download e escolha **Manter**.
2. Se aparecer **O Windows protegeu o computador**, clique em **Mais informações** e em **Executar assim mesmo**.

### No Android

1. O navegador pode dizer que o arquivo pode ser perigoso. Isso aparece para aplicativos baixados fora da loja.
2. Na primeira vez, o Android pede para permitir que o navegador instale aplicativos. Permita, volte e toque em **Instalar**. Depois, você pode desligar essa permissão do navegador.
3. Se o Play Protect disser que não conhece o aplicativo, escolha instalar mesmo assim.

Os nomes dos botões mudam um pouco conforme a versão e a marca do aparelho.

### Quando parar

**Não desligue o antivírus para instalar o SEIVA.** Se ele mostrar o nome de um vírus ou apagar o arquivo, não instale. Mande uma captura da tela a quem convidou você para o grupo.

## Conferir o arquivo

Cada versão traz, no fim da descrição, um código SHA-256 para cada arquivo. No Windows, abra o PowerShell na pasta do download e rode:

```powershell
Get-FileHash .\SEIVA.exe
```

O resultado precisa ser igual ao código publicado. Maiúsculas e minúsculas não importam. Se for diferente, apague o arquivo e baixe de novo por esta página.

## Atualizar

O SEIVA avisa quando há uma versão nova e confere o arquivo antes de instalar. No Android, isso vale a partir da 0.3.2.

Para trocar à mão no PC, encerre o SEIVA (botão direito no ícone perto do relógio, **Sair**) e troque só o `SEIVA.exe`, na mesma pasta. Mantenha a pasta `correio-data`. No Android, instale por cima, sem desinstalar.

## Antes de usar

É uma versão de teste e não passou por auditoria de segurança. Não use para assuntos sigilosos.
