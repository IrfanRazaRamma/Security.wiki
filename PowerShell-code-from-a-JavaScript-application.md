In this example, the spawn function is used to start a new instance of the powershell.exe executable and run a script located at C:\\path\\to\\script.ps1. The output from the script is logged to the console using the stdout and stderr event listeners. The script execution is ended by calling powershell.stdin.end().
#########

`const { spawn } = require('child_process');

const powershell = spawn('powershell.exe', ['-File', 'C:\\path\\to\\script.ps1']);

powershell.stdout.on('data', (data) => {
  console.log(`PowerShell Data: ${data}`);
});

powershell.stderr.on('data', (data) => {
  console.error(`PowerShell Errors: ${data}`);
});

powershell.on('exit', (code) => {
  console.log(`PowerShell Script executed with code: ${code}`);
});

powershell.stdin.end();
`