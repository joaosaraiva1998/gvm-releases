# Segurança

## Verificar um instalador

Cada instalador tem um ficheiro `.sha256` com a sua impressão digital e um ficheiro `.sig` com a assinatura que a aplicação confirma. Em PowerShell:

```powershell
Get-FileHash .\GroupVolumeManager_Setup.exe -Algorithm SHA256
```

O valor tem de ser igual ao que está no ficheiro `.sha256` da mesma Release. Se for diferente, não executes o ficheiro.

## O que esta verificação garante

Deteta um ficheiro danificado ou trocado. A aplicação confirma ainda, antes de instalar uma atualização, uma assinatura feita com uma chave que só o autor tem, por isso uma versão publicada por outra pessoa não é aceite. Isto não é o mesmo que a assinatura digital do Windows, que este instalador não tem.

## Versões com correções

Só a versão mais recente recebe correções.
