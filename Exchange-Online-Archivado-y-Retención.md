# Politicas de retención:
## Comprobar las politicas de retención de un usuario:

```PowerShell
Connect-ExchangeOnline

$usuario = "usuario@dominio.com"

$retentionPolicy = (Get-EXOMailbox -Identity $usuario -Properties RetentionPolicy | Select-Object RetentionPolicy).RetentionPolicy

Clear-Host
Write-Host "Las etiquetas de retencion para el usuario" $usuario
Write-Host
(Get-RetentionPolicy -Identity $retentionPolicy | select-object RetentionPolicyTagLinks).RetentionPolicyTagLinks
```

## Forzar el archivado cuando asignas una política:

```PowerShell
Connect-ExchangeOnline

$buzon = "usuario@dominio.com"

Start-ManagedFolderAssistant -Identity $buzon
```

## Archivado Autoexpandido de Exchange Online.
Para que el archivado autoexpandido hasta los 1.5Tb (como máximo) funcione, debemos asignar una licencia de Exchange Plan 2 o un Plan 1 con el módulo de archivado de Exchange.

Aparte de asingar la licencia debemos hacer uso de PowerShell para activar la opción.

Podemos activarlo por usuario:
```PowerShell
Enable-Mailbox <user mailbox> -AutoExpandingArchive
```

Podemos activarlo para toda la organización:
```PowerShell
Set-OrganizationConfig -AutoExpandingArchive
```


# Limites de Exchange Online:

https://learn.microsoft.com/en-us/office365/servicedescriptions/exchange-online-service-description/exchange-online-limits

# Explicación de los planes de Exchange Online:

![image](https://github.com/mzueras/PowerShell.Publico/assets/81650961/f6f7c38a-39cc-4dd1-9899-fcfd293c13d2)




