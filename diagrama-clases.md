# Diagrama de clases - Campus Recruitment

```mermaid
classDiagram
class Universidad {
  +nombre: string
}

class Curso {
  +nombre: string
}

class ReclutamientoCampus {
  +anio: int
}

class Empresa {
  +nombre: string
  +campo: string
}

class HRContacto {
  +nombre: string
  +telefono: string
  +email: string
}

class VisitaCampus {
  +fecha: date
}

class Estudiante {
  +nombre: string
  +matricula: string
  +proyectosCompletados: int
}

class Proyecto {
  +titulo: string
  +mentor: string
  +duracion: string
  +tecnologia: string
  +calificacion: string
}

Universidad "1" --> "0..*" Curso : ofrece
Universidad "1" --> "0..*" ReclutamientoCampus : organiza
ReclutamientoCampus "1" --> "1..*" Empresa : invita
ReclutamientoCampus "1" --> "1..*" Curso : enfoca
Empresa "1" --> "1" HRContacto : tiene
Empresa "1" --> "0..*" VisitaCampus : realiza
ReclutamientoCampus "1" --> "0..*" VisitaCampus : agenda

Curso "1" --> "0..*" Estudiante : inscribe
Estudiante "1" --> "0..*" Proyecto : completa

note for ReclutamientoCampus "Max 3 empresas por campo"
```

Notas:
- `proyectosCompletados` puede derivarse del conteo de `Proyecto`.
- `VisitaCampus` registra la fecha de visita por empresa.
