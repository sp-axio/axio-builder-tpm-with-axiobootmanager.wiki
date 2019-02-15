1. To add signature to your firmware image, run:

`axsign.exe -t builder_stm32 axio-builder-tpm.bin private.pem`

2. To flash Axio-Builder-TPM:

First, Open "Control Panel" -> "Device Manager" and check # of your COM port connected to Axio-Builder-TPM via USB port.

Run:

`axtool.exe -t builder_stm32 -f axio-builder-tpm.bin.00000000.sig COM{your COM port number}`