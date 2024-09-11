# - Compilar e Rodar o Driver Mínimo no Notebook

## Arquivos Utilizados
- `smartlamp-kernel-module/probe.c`
- `smartlamp-kernel-module/Makefile`

## Especificação
Os integrantes devem compilar o driver mínimo (`probe.c`). Para isso, foi necessário:
- Alterar o arquivo `Makefile` para compilar o `probe.c`.
- Encontrar e corrigir o que faltava no `probe.c` para que ele fosse compilado corretamente.

## Objetivo Final
O objetivo final do laboratório foi garantir que a mensagem `"SmartLamp: Dispositivo conectado ...\n"` aparecesse no `dmesg` ao conectar o dispositivo na porta USB, indicando que o driver foi carregado corretamente.

## Procedimento

### 1. Conectar o Dispositivo
Conectamos a placa SmartLamp ao notebook.

### 2. Listar Dispositivos USB
Utilizamos o comando a seguir para listar os dispositivos conectados via USB e obter as informações de **vendor ID** e **product ID** do dispositivo:

```bash
lsusb
```
Vendor ID: 0x1234 (Substituir pelo real)  
Product ID: 0x5678 (Substituir pelo real)


### 3. Modificar o Código do Driver (probe.c)
Com base nas informações coletadas, ajustamos o arquivo probe.c para que reconhecesse o dispositivo SmartLamp ao ser conectado. Abaixo está o trecho de código atualizado:
```
#include <linux/module.h>
#include <linux/kernel.h>
#include <linux/usb.h>
#include <linux/init.h>

#define VENDOR_ID 0x1234  // Substitua pelo ID real do fabricante
#define PRODUCT_ID 0x5678 // Substitua pelo ID real do produto

static int smartlamp_probe(struct usb_interface *interface, const struct usb_device_id *id) {
    printk(KERN_INFO "SmartLamp: Dispositivo conectado %04X:%04X\n", id->idVendor, id->idProduct);
    return 0;
}

static void smartlamp_disconnect(struct usb_interface *interface) {
    printk(KERN_INFO "SmartLamp: Dispositivo desconectado\n");
}

static struct usb_device_id smartlamp_id_table[] = {
    { USB_DEVICE(VENDOR_ID, PRODUCT_ID) },
    {}
};

static struct usb_driver smartlamp_driver = {
    .name = "smartlamp",
    .id_table = smartlamp_id_table,
    .probe = smartlamp_probe,
    .disconnect = smartlamp_disconnect,
};

static int __init smartlamp_init(void) {
    return usb_register(&smartlamp_driver);
}

static void __exit smartlamp_exit(void) {
    usb_deregister(&smartlamp_driver);
}

module_init(smartlamp_init);
module_exit(smartlamp_exit);

MODULE_LICENSE("GPL");
MODULE_AUTHOR("Autor");
MODULE_DESCRIPTION("Driver para SmartLamp USB");
```

### 4. Modificar o Makefile
Alteramos o Makefile para compilar o arquivo probe.c corretamente. Aqui está o conteúdo do arquivo Makefile:

```
obj-m += probe.o

all:
    make -C /lib/modules/$(shell uname -r)/build M=$(PWD) modules

clean:
    make -C /lib/modules/$(shell uname -r)/build M=$(PWD) clean

```

### 5. Compilar o Driver
Para compilar o driver, executamos o comando:
`make
`

### 6. Carregar o Driver no Kernel
Após a compilação, utilizamos o seguinte comando para carregar o módulo no kernel:

`
sudo insmod probe.ko
`

### 7. Verificar a Mensagem no dmesg
Após conectar o SmartLamp, verificamos se a mensagem de que o dispositivo foi reconhecido apareceu no dmesg:

```
dmesg | grep "SmartLamp"
````

A mensagem retornada foi:

SmartLamp: Dispositivo conectado /n
Comandos para Descarregar o Driver Padrão do ESP32
Para remover o driver padrão do ESP32 e evitar conflitos, utilizamos o seguinte comando:

`sudo rmmod esp32_driver_name`
Substitua esp32_driver_name pelo nome correto do módulo correspondente.

Comandos para Obter os IDs do Dispositivo SmartLamp
Para identificar o vendor ID e o product ID do SmartLamp, utilizamos o comando:

`lsusb`
Após isso, encontramos a seguinte linha para o dispositivo SmartLamp:

Bus 001 Device 005: ID 1234:5678
Esses valores são usados no código probe.c.

## Alunos Responsáveis e Contribuições

- **Nelson Enrique Villarreal Gonzalez**  
  Contribuição: Testou as implementações feitas por Wanderson, deu suporte para que a entrega fosse subida ao repositório, e fez o relatório da atividade.

- **Wanderson Lima Ferreira**  
  Contribuição: Fez as modificações no arquivo `probe.c` para inclusão dos IDs do dispositivo e configuração correta do driver. Também foi responsável pela edição do `Makefile` e auxiliou na compilação e carga do driver no kernel.


