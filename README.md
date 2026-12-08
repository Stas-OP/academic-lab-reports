# Academic Lab Reports

Скилл Codex для выполнения лабораторных и практических работ ТУСУРа по методичке и оформления отчётов в Report Helper.

## Установка в Codex на Windows

```powershell
$skillsDirectory = Join-Path $env:USERPROFILE '.codex\skills'
New-Item -ItemType Directory -Force -Path $skillsDirectory | Out-Null
git clone https://github.com/Stas-OP/academic-lab-reports.git (Join-Path $skillsDirectory 'academic-lab-reports')
```

Для работы с библиотекой отчётов и экспорта в DOCX и PDF нужен подключённый сервер Report Helper с инструментами `mcp__reportwriter__*`.

Заполните [профиль студента](references/student-profile.md) в локальной копии, если нужны данные для титульного листа. В чате Codex вызовите `$academic-lab-reports` и приложите методичку и исходные материалы.
