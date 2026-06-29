# Do-Until-Demo-ps1
# Simple Do Until loop for validation
do {
    #Prompt the user for input
    $input = (Read-Host "Enter the number between 1 and 10") -as [int]

    # Check if the input is valid
    if ($input -eq $null) {
        # If conversion fails, it's not a number
        Write-Host "That's not a number! Please try again."
    } elseif ($input -lt 1 -or $input -gt 10) {
        # If it's a number but out of range
        Write-Host "That number ius out of range! Please try again!"
    }
    
} until ($input -ge 1 -and $input -le 10)

# Congradulate the user on entering a valid number
Write-Host "Good Job! You entered a valud number: $input"
