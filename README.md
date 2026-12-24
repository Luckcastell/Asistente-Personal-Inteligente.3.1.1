# Suriel — Asistente Personal Inteligente 3.1.1

Aplicación de escritorio para Windows desarrollada en C# y .NET, correspondiente a la segunda etapa de Suriel, un proyecto personal de asistente de inteligencia artificial. Esta versión explora una interfaz nativa y una gestión de conversaciones y archivos distinta a la implementación anterior en Python.

## Funcionalidades

- Interfaz gráfica nativa con Windows Forms.
- Conversación mediante la API de Groq.
- Dos modos de operación: IA base y consulta con una base de conocimiento basada en archivos.
- Cinco historiales de conversación independientes por modo, con almacenamiento local.
- Incorporación y gestión de referencias a archivos utilizados como contexto.
- Lectura en voz alta de las respuestas, con controles de activación y volumen.
- Procesamiento asíncrono de las solicitudes desde la interfaz.

## Tecnologías

- C# y .NET 8 para Windows.
- Windows Forms.
- Groq API, mediante solicitudes HTTP y JSON.
- System.Speech para síntesis de voz.

## Arquitectura

| Archivo | Responsabilidad |
| --- | --- |
| `Suriel/Suriel/Program.cs` | Punto de entrada de la aplicación |
| `VentanaPrincipal.cs` | Lógica e interacciones de la interfaz |
| `VentanaPrincipal.Designer.cs` | Definición de los controles visuales |
| `GestorGroq.cs` | Solicitudes al modelo, contexto e historiales |
| `GestorVoz.cs` | Síntesis de voz y controles de audio |
| `Suriel.csproj` | Configuración y dependencias de .NET |

El modo de base de conocimiento lee contenido textual para incorporarlo al contexto enviado al modelo. A diferencia de la versión 2.1, esta implementación no utiliza una base vectorial ChromaDB ni el pipeline de LangChain. Aunque el selector admite archivos PDF, la lectura actual se basa en texto; no debe considerarse un lector de PDF completo.

## Requisitos y compilación

- Windows.
- SDK de .NET 8 y soporte de desarrollo de escritorio.
- Visual Studio con herramientas para aplicaciones Windows Forms (opcional).
- Cuenta de Groq para utilizar el servicio.

Antes de ejecutar esta versión histórica, se debe adaptar la configuración de autenticación para utilizar una clave propia a través de una variable de entorno o un gestor de secretos; no incluir claves en el código.

Abrir `Suriel/Suriel.sln` en Visual Studio o, una vez revisada la configuración, restaurar y compilar el proyecto:

```powershell
dotnet restore .\Suriel\Suriel.sln
dotnet build .\Suriel\Suriel.sln
```

La compilación y la compatibilidad con las dependencias actuales requieren validación; el proyecto no cuenta con una distribución estable.

## Evolución

- [Suriel 2.1 — Python](https://github.com/Luckcastell/Asistente-Personal-Inteligente.2.1): etapa previa basada en FastAPI, LangChain y ChromaDB.
- Suriel 3.1.1 — C#: última versión implementada de la etapa de escritorio nativa.

El proyecto se encuentra pausado. La versión 3.2.1 fue una evolución prevista que no llegó a desarrollarse.
