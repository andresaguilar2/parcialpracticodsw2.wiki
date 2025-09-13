```mermaid
mindmap
  root((Atributos de Calidad))
    Disponibilidad (Alto, Alto) :::important
      EC1: El sistema debe estar disponible 99.9% del tiempo
    Rendimiento (Alto, Alto)
      EC2: Responder en menos de 2s con 500 usuarios concurrentes
    Seguridad (Alto, Medio)
      EC3: Proteger datos sensibles (TLS y autenticación fuerte)
    Escalabilidad (Alto, Medio)
      EC4: Soportar el doble de usuarios en picos de demanda
    Interoperabilidad (Medio, Alto)
      EC5: Integrarse con sistemas municipales vía API REST
    Usabilidad (Medio, Medio)
      EC6: Cumplir estándares WCAG y ser accesible
    Mantenibilidad (Medio, Medio)
      EC7: Permitir cambios en menos de 4h de esfuerzo
