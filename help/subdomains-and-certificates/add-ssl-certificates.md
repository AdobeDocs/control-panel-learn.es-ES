---
title: Adición de certificados SSL
description: Aprenda añadir certificados SSL para proteger subdominios.
feature: Control Panel
jira: KT-4219
thumbnail: 31317.jpg
doc-type: feature video
activity: use
team: PM
role: Admin
level: Experienced
exl-id: 7937499a-8267-4ce6-a93c-65c0c5e4e582
TQID: 'https://experienceleague.adobe.com/0bt8fHWusGHKrXc-ireqA25Eo75SA2pCj9MhADcHBxA'
product_v2:
  - id: dfc56824-e8b9-499e-85d4-21aedb507314
    internal-label: Campaign
feature_v2:
  - id: ae9127b0-c11d-467b-903d-a84cef43f6ed
    internal-label: Control Panel
role_v2:
  - id: c66ffd68-0f65-42bb-aa23-b4020f12e0bd
    internal-label: Admin
level_v2:
  - id: d378ca77-2da1-4f39-ad92-1917fe974a38
    internal-label: Experienced
source-git-commit: e4a8e51ee4016895090eb90d528d0a2707fd0225
workflow-type: tm+mt
source-wordcount: '290'
ht-degree: 95%
---
# Adición de certificados SSL

El [!UICONTROL Panel de control] de Adobe Campaign le permite añadir certificados SSL para proteger sus subdominios.

## Acceso a la administración del subdominio con el panel de control de Campaign

Para acceder a la administración de subdominios en panel de control de Campaign, vaya a:

* [Inicio de Experience Cloud](https://experience.adobe.com/#/home) > Selector de soluciones: **[!DNL Campaign]** > tarjeta de **[!UICONTROL Panel de control]** > tarjeta de **[!UICONTROL Subdominios y certificados]**

  o
* Directamente desde la dirección URL: [https://experience.adobe.com/#/controlpanel/domain](https://experience.adobe.com/#/controlpanel/domain)

## Pasos para añadir los certificados SSL

Para añadir los certificados SSL se requieren tres pasos:

### &#x200B;1. Generar solicitudes de firma de certificado

Se requiere la solicitud de firma de certificado (CSR) para la compra de un certificado SSL. Es necesario que se genere para la instancia y los subdominios que planea proteger.

En el siguiente vídeo se describe cómo generar una solicitud de firma de certificado en el Panel de control de Campaign.

>[!VIDEO](https://video.tv.adobe.com/v/36011?captions=spa&learn=on){transcript=true}

*Generar solicitudes de firma de certificado (2:36 min)*

>[!NOTE]
>
>Se han llevado a cabo varias mejoras en el proceso de generación de CSR:
>
>* Al generar una CSR, ahora puede seleccionar uno de los subdominios incluidos como Nombre común.
>* Ahora puede copiar el resumen de la CSR antes de generarla.
>* Una vez que se ha generado una CSR, puede descargarla de nuevo desde los registros de trabajos. Esta función no se aplica a los certificados generados antes de esta versión.
>
>![Descargar CSR](/help/assets/download-csr.gif)
>
>Consulte la [documentación del producto](https://experienceleague.adobe.com/docs/control-panel/using/subdomains-and-certificates/renew-ssl/renewing-subdomain-certificate.html?lang=es) para obtener más información.
>

### &#x200B;2. Comprar certificado SSL

Después de obtener el CSR, debe comprar el certificado SSL de una autoridad certificadora aprobada por su organización.

### &#x200B;3. Instalar certificados SSL

Una vez que haya obtenido el certificado SSL, debe instalarlo para los subdominios que planea proteger.

El siguiente vídeo explica cómo instalar los certificados SSL en el [!UICONTROL Panel de control].

>[!VIDEO](https://video.tv.adobe.com/v/36010?captions=spa&learn=on){transcript=true}

*Instalar certificados SSL (1:25 min)*


