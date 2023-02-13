#single command that sets the csc variable to csc.exe#, checks if the file exists in the current directory, and if it does, compiles and executes a C# program that says "Hello, World!" in PowerShell:

`@echo off & set "csc=csc.exe" & if exist "%csc%" (echo Found %csc%. Executing the command... & echo "using System; using System.Management.Automation; namespace ConsoleApp { class Program { static void Main() { using (var powerShell = PowerShell.Create()) { powerShell.AddScript(""Write-Output 'Hello, World!'""); var results = powerShell.Invoke(); foreach (var result in results) { Console.WriteLine(result); } } } } }" | %csc% /t:library /unsafe /reference:System.Management.Automation.dll /out:run.exe /target:exe /platform:anycpu /stdin) else (echo %csc% not found.)`


