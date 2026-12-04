# Solutto AI Assistant for Moodle

[Español](#español) · [Privacy and data handling](PRIVACY.md)

Solutto AI Assistant (`local_aiassistant`) connects Moodle to the Solutto hosted service. Learners and staff can ask about documents published for their site or course. The assistant uses current Moodle permissions to select the relevant published material. Moodle administrators can manage document access, usage rules and reporting.

## Get started

1. Confirm that your site runs Moodle 4.5 LTS or later and that HTTPS and Moodle cron are working. Upgrade checks for plugin 1.10.2 passed on Moodle 4.5.15 and 5.3 with PHP 8.3.
2. As a Moodle administrator, back up your site. In **Site administration → Plugins → Install plugins**, upload the plugin ZIP and follow Moodle's prompts.
3. In **Site administration → Plugins → Local plugins → AI Assistant**, apply the connection profile supplied by Solutto through the agreed secure channel. Enable delegated bootstrap and run the connection check from **Central service connection**.
4. Configure your organisation's OpenAI or Anthropic account for generative AI through the secure onboarding process. Your AI provider bills generative usage separately.
5. Check site and course permissions before publishing documents or enabling chat. Test with an account that has the same Moodle role as your intended users.

The Moodle plugin code is licensed under GNU GPL v3 or later. An active Solutto hosted-service account is required to use the assistant.

## Report a problem

Use [GitHub Issues](https://github.com/Solutto-Consulting/moodle-aiassistant-support/issues) for reproducible plugin bugs and suggestions. Include the Moodle, plugin and PHP versions, the affected role, steps to reproduce, and the expected and actual results. Use synthetic data in any screenshot or example.

For issues involving account setup, personal data or confidential details, email [info@soluttoconsulting.com](mailto:info@soluttoconsulting.com). Keep credentials, connection profiles, chat transcripts and private documents out of public issues.

## Español

Solutto AI Assistant (`local_aiassistant`) conecta Moodle con el servicio alojado de Solutto. Estudiantes y personal pueden consultar los documentos publicados del sitio o del curso. El asistente aplica los permisos vigentes de Moodle al seleccionar el material pertinente. La administración del sitio puede gestionar el acceso documental, las reglas de uso y los informes. Consulta el [resumen de privacidad y tratamiento de datos](PRIVACY.md#español).

### Instalación y configuración

1. Comprueba que tu sitio utiliza Moodle 4.5 LTS o posterior y que HTTPS y cron están operativos. Las comprobaciones de actualización del plugin a la versión 1.10.2 se superaron en Moodle 4.5.15 y 5.3 con PHP 8.3.
2. Con acceso de administración de Moodle, realiza una copia de seguridad. En **Administración del sitio → Plugins → Instalar plugins**, carga el ZIP y sigue las indicaciones de Moodle.
3. En **Administración del sitio → Plugins → Plugins locales → AI Assistant**, aplica el perfil de conexión que Solutto te facilita por el canal seguro acordado. Activa el bootstrap delegado y comprueba la conexión desde **Conexión del servicio central**.
4. Configura la cuenta de OpenAI o Anthropic de tu organización mediante el proceso seguro de alta. Tu proveedor de IA factura por separado el consumo generativo.
5. Comprueba los permisos del sitio y del curso antes de publicar documentos o habilitar el chat. Prueba con una cuenta que tenga el mismo rol de Moodle que los usuarios previstos.

El código del plugin Moodle se distribuye bajo GNU GPL v3 o posterior. El asistente requiere una cuenta activa del servicio alojado de Solutto.

### Comunicar una incidencia

Usa el [registro público de GitHub](https://github.com/Solutto-Consulting/moodle-aiassistant-support/issues) para comunicar errores reproducibles y sugerencias. Indica las versiones de Moodle, del plugin y de PHP, el rol afectado, los pasos para reproducir el problema y los resultados esperado y observado. Usa datos sintéticos en las capturas y ejemplos.

Para incidencias sobre el alta, datos personales o información confidencial, escribe a [info@soluttoconsulting.com](mailto:info@soluttoconsulting.com). Mantén fuera del registro público las credenciales, los perfiles de conexión, las transcripciones y los documentos privados.

Desarrollo, documentación y revisión · Solutto Consulting LLC y Gilson Rincón.
