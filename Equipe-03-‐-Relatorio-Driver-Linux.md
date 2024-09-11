# Relatório de Configuração e Teste de Driver USB para SmartLamp

## 1. Introdução

Este relatório descreve a configuração e o teste de um driver USB desenvolvido para um dispositivo denominado SmartLamp, que utiliza um chip serial CP2102. O objetivo principal do driver é detectar e reconhecer o dispositivo quando ele é conectado à porta USB e liberar recursos quando o dispositivo é desconectado.

## 2. Descrição do Driver

O driver foi desenvolvido para o kernel Linux e é responsável pela comunicação com o SmartLamp via USB. A seguir, detalharemos a configuração do driver e o código que o suporta.

### 2.1. Código Fonte

O código fonte do driver é apresentado abaixo com comentários explicativos:

```c
#include <linux/module.h>
#include <linux/usb.h>
#include <linux/slab.h>

MODULE_AUTHOR("DevTITANS <devtitans@icomp.ufam.edu.br>");
MODULE_DESCRIPTION("Driver de acesso ao SmartLamp (ESP32 com Chip Serial CP2102)");
MODULE_LICENSE("GPL");

#define MAX_RECV_LINE 100 // Tamanho máximo de uma linha de resposta do dispositivo USB

static struct usb_device *smartlamp_device;        // Referência para o dispositivo USB
static uint usb_in, usb_out;                       // Endereços das portas de entrada e saída da USB
static char *usb_in_buffer, *usb_out_buffer;       // Buffers de entrada e saída da USB
static int usb_max_size;                           // Tamanho máximo de uma mensagem USB

#define VENDOR_ID   0x10c4 /* VendorID do SmartLamp */
#define PRODUCT_ID  0xea60 /* ProductID do SmartLamp */
static const struct usb_device_id id_table[] = { { USB_DEVICE(VENDOR_ID, PRODUCT_ID) }, {} };

static int  usb_probe(struct usb_interface *ifce, const struct usb_device_id *id); // Executado quando o dispositivo é conectado na USB
static void usb_disconnect(struct usb_interface *ifce);  

MODULE_DEVICE_TABLE(usb, id_table);
bool ignore = true;

static struct usb_driver smartlamp_driver = {
    .name        = "smartlamp",     // Nome do driver
    .probe       = usb_probe,       // Executado quando o dispositivo é conectado na USB
    .disconnect  = usb_disconnect,  // Executado quando o dispositivo é desconectado na USB
    .id_table    = id_table,        // Tabela com o VendorID e ProductID do dispositivo
};

module_usb_driver(smartlamp_driver);

// Executado quando o dispositivo é conectado na USB
static int usb_probe(struct usb_interface *interface, const struct usb_device_id *id) {
    struct usb_endpoint_descriptor *usb_endpoint_in, *usb_endpoint_out;

    printk(KERN_INFO "SmartLamp: Dispositivo conectado ...\n");

    // Detecta portas e aloca buffers de entrada e saída de dados na USB
    smartlamp_device = interface_to_usbdev(interface);
    ignore =  usb_find_common_endpoints(interface->cur_altsetting, &usb_endpoint_in, &usb_endpoint_out, NULL, NULL);  // AQUI
    usb_max_size = usb_endpoint_maxp(usb_endpoint_in);
    usb_in = usb_endpoint_in->bEndpointAddress;
    usb_out = usb_endpoint_out->bEndpointAddress;
    usb_in_buffer = kmalloc(usb_max_size, GFP_KERNEL);
    usb_out_buffer = kmalloc(usb_max_size, GFP_KERNEL);

    return 0;
}

// Executado quando o dispositivo USB é desconectado da USB
static void usb_disconnect(struct usb_interface *interface) {
    printk(KERN_INFO "SmartLamp: Dispositivo desconectado.\n");
    kfree(usb_in_buffer);                   // Desaloca buffers
    kfree(usb_out_buffer);
}

2.2. Componentes do Driver
Inclusões e Definições: O driver inclui as bibliotecas necessárias (module.h, usb.h, slab.h) e define algumas macros e variáveis importantes, como MAX_RECV_LINE, buffers de entrada e saída, e IDs do dispositivo USB.
Estruturas e Funções: O driver utiliza usb_device_id para identificar o dispositivo e define funções para lidar com eventos de conexão (usb_probe) e desconexão (usb_disconnect).
3. Configuração do Driver
3.1. Identificação do Dispositivo
Os IDs do fabricante e do produto (VENDOR_ID e PRODUCT_ID) foram definidos como 0x10c4 e 0xea60, respectivamente, que correspondem ao SmartLamp. Esses IDs são essenciais para o driver identificar e se comunicar com o dispositivo específico.

3.2. Funções do Driver
usb_probe: Função chamada quando o dispositivo é conectado. Ela aloca buffers e configura os endpoints de comunicação USB.
usb_disconnect: Função chamada quando o dispositivo é desconectado. Ela libera os buffers alocados.
4. Teste do Driver
4.1. Procedimento de Teste
Para testar o driver, foram realizados os seguintes passos:

Conexão do Dispositivo: Conectamos a placa Arduino ESP32 ao sistema.
Verificação da Conexão: O log do kernel (dmesg) foi verificado para garantir que a mensagem de conexão ("SmartLamp: Dispositivo conectado ...") fosse exibida corretamente.
Desconexão do Dispositivo: O dispositivo foi desconectado da porta USB.
Verificação da Desconexão: O log do kernel foi verificado novamente para garantir que a mensagem de desconexão ("SmartLamp: Dispositivo desconectado.") fosse exibida corretamente.
4.2. Resultados
Conexão: A mensagem "SmartLamp: Dispositivo conectado ..." foi exibida no log do kernel, indicando que o dispositivo foi corretamente detectado e que o driver foi executado conforme esperado.
Desconexão: A mensagem "SmartLamp: Dispositivo desconectado." foi exibida, indicando que o driver tratou corretamente a remoção do dispositivo e liberou os recursos alocados.
5. Conclusão
O teste do driver USB para o SmartLamp foi bem-sucedido. O driver foi capaz de detectar quando o dispositivo foi conectado e desconectado da porta USB, e os recursos foram gerenciados corretamente. Com base nos resultados, o driver está configurado corretamente e funcionando conforme o esperado para as operações básicas de conexão e desconexão do dispositivo.