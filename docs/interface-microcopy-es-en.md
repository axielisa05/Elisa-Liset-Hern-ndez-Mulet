# Betweeneli — interface microcopy (Spanish and English)

**Project:** Betweeneli  
**Owner:** Elisa Liset Hernández Mulet  
**Status:** proposed UI copy; review against final product/legal wording before implementation.  
**Languages:** Spanish (ES) and English (EN).

This copy deck provides concise, warm, adult, non-dating language for the first-use experience. It is not legal text, a promise of available features, or evidence of implemented localization. Terms and Privacy Notice must be supplied and approved separately.

## 1. Voice principles

- Respectful, clear, warm, and adult; never infantilizing.
- Invite participation without pressure.
- Explain why information is requested and who can see it.
- Avoid exaggerated safety promises such as “100% safe”.
- Do not imply a feature exists until it is implemented and tested.
- Use consistent terms: “comunidad / community”, “privacidad / privacy”, “visibilidad / visibility”, “bloquear / block”, “reportar / report”.
- Use inclusive language naturally; do not force disclosure of gender identity or other sensitive traits.

## 2. Welcome

| Key | Español | English |
|---|---|---|
| welcome.title | Un espacio para conectar, compartir y crecer juntas. | A place to connect, share and grow together. |
| welcome.body | Amistad, cultura, aprendizaje, viajes, actividades y nuevas oportunidades. | Friendship, culture, learning, travel, activities and new opportunities. |
| welcome.not_dating | Betweeneli no es una app de citas. | Betweeneli is not a dating app. |
| welcome.create | Crear cuenta | Create account |
| welcome.sign_in | Ya tengo una cuenta | I already have an account |
| language.label | Idioma | Language |

## 3. Authentication

| Key | Español | English |
|---|---|---|
| auth.create_title | Crea tu cuenta | Create your account |
| auth.signin_title | Te damos la bienvenida | Welcome back |
| auth.email | Correo electrónico | Email address |
| auth.password | Contraseña | Password |
| auth.password_show | Mostrar contraseña | Show password |
| auth.password_hide | Ocultar contraseña | Hide password |
| auth.create_button | Continuar | Continue |
| auth.signin_button | Iniciar sesión | Sign in |
| auth.forgot | ¿Olvidaste tu contraseña? | Forgot your password? |
| auth.have_account | ¿Ya tienes una cuenta? | Already have an account? |
| auth.no_account | ¿Aún no tienes cuenta? | New to Betweeneli? |
| auth.network_error | No pudimos conectar. Comprueba tu conexión e inténtalo de nuevo. | We couldn't connect. Check your connection and try again. |
| auth.generic_error | No pudimos completar la solicitud. Inténtalo de nuevo. | We couldn't complete that request. Please try again. |
| auth.recovery_sent | Si la dirección puede recibir instrucciones de recuperación, las enviaremos allí. | If that address can receive recovery instructions, we'll send them there. |

## 4. Adult eligibility and agreements

| Key | Español | English |
|---|---|---|
| eligibility.title | Antes de continuar | Before you continue |
| eligibility.confirm | Confirmo que tengo 18 años o más. | I confirm that I am 18 or older. |
| eligibility.underage | Betweeneli es una comunidad para personas adultas. No podemos continuar con el registro. | Betweeneli is a community for adults. We can't continue with registration. |
| legal.terms | Términos de uso | Terms of Use |
| legal.privacy | Aviso de privacidad | Privacy Notice |
| legal.required | Obligatorio | Required |
| legal.optional | Opcional | Optional |
| legal.accept_terms | Acepto los Términos de uso. | I agree to the Terms of Use. |
| legal.optional_consent | Quiero recibir comunicaciones opcionales. | I'd like to receive optional communications. |
| legal.optional_note | Puedes cambiar esta preferencia más adelante. | You can change this preference later. |

The final legal acceptance labels and consent language must match the approved legal documents and applicable requirements. Never preselect optional consent.

## 5. Progressive profile

| Key | Español | English |
|---|---|---|
| profile.title | Cuéntanos un poco sobre ti | Tell us a little about yourself |
| profile.name | Nombre que quieres mostrar | Name you'd like to display |
| profile.bio | Una breve presentación (opcional) | A short introduction (optional) |
| profile.photo | Añadir una foto (opcional) | Add a photo (optional) |
| profile.interests | ¿Qué te gusta hacer? | What do you enjoy? |
| profile.location | Ciudad o país (opcional) | City or country (optional) |
| profile.visibility_hint | Antes de guardar, podrás revisar quién puede ver cada dato. | Before saving, you can review who can see each detail. |
| profile.skip | Lo haré más tarde | I'll do this later |
| profile.save | Guardar y continuar | Save and continue |

## 6. Privacy and discovery

| Key | Español | English |
|---|---|---|
| privacy.title | Tú decides qué compartir | You choose what to share |
| privacy.body | Revisa estas opciones y cámbialas cuando quieras. | Review these choices and change them whenever you like. |
| privacy.profile | Visibilidad de mi perfil | Profile visibility |
| privacy.discovery | Permitir que me encuentren | Allow others to find me |
| privacy.pause | Pausar mi visibilidad | Pause my visibility |
| privacy.location | Tu ubicación exacta no se muestra públicamente por defecto. | Your exact location isn't publicly shown by default. |
| privacy.save | Guardar preferencias | Save preferences |
| privacy.saved | Tus preferencias se han guardado. | Your preferences have been saved. |
| privacy.error | No pudimos guardar los cambios. Inténtalo de nuevo. | We couldn't save your changes. Please try again. |

Use these messages only when the backend has confirmed the corresponding behavior. Do not promise privacy controls that are not enforced by authorization policies.

## 7. Home and empty states

| Key | Español | English |
|---|---|---|
| home.greeting | ¡Hola! | Hello! |
| home.prompt | ¿Qué te gustaría explorar hoy? | What would you like to explore today? |
| home.empty_title | Este espacio está empezando | This space is just getting started |
| home.empty_body | Cuando haya contenido disponible, lo encontrarás aquí. | When content is available, you'll find it here. |
| home.retry | Volver a intentar | Try again |
| home.offline | No tienes conexión. Algunas funciones pueden no estar disponibles. | You're offline. Some features may be unavailable. |

## 8. Safety and consequential actions

| Key | Español | English |
|---|---|---|
| safety.block | Bloquear | Block |
| safety.report | Reportar | Report |
| safety.block_confirm_title | ¿Quieres bloquear a esta persona? | Do you want to block this person? |
| safety.block_confirm_body | No podrá interactuar contigo mediante las funciones cubiertas por el bloqueo. | They won't be able to interact with you through features covered by blocking. |
| safety.report_title | Cuéntanos qué ocurrió | Tell us what happened |
| safety.report_private | Tu reporte se tratará de forma confidencial y no se mostrará a la persona reportada. | Your report will be handled confidentially and won't be shown to the person you're reporting. |
| safety.cancel | Cancelar | Cancel |
| safety.confirm | Confirmar | Confirm |
| safety.done | Listo | Done |

The blocking explanation must accurately describe the implemented scope across discovery, messaging, groups, events, and backend endpoints. The report confidentiality statement must be reviewed against actual staff access and operational processes before use.

## 9. Loading, errors, and persistence

| Key | Español | English |
|---|---|---|
| state.loading | Cargando… | Loading… |
| state.saving | Guardando… | Saving… |
| state.saved | Guardado | Saved |
| state.required | Este campo es obligatorio. | This field is required. |
| state.invalid_email | Escribe un correo electrónico válido. | Enter a valid email address. |
| state.try_again | Inténtalo de nuevo | Try again |
| state.session_expired | Tu sesión ha caducado. Inicia sesión de nuevo. | Your session has expired. Please sign in again. |
| state.unsaved | Hay cambios sin guardar. | You have unsaved changes. |
| state.no_connection | No hay conexión disponible. | No connection is available. |

Only show “Guardado / Saved” after confirmed persistence. Do not show a success message merely because a button was tapped.

## 10. Localization QA

- [ ] All visible strings are stored in localization resources, not scattered through screen components.
- [ ] Spanish and English are both complete for labels, hints, errors, empty states, accessibility labels, and confirmation dialogs.
- [ ] Layouts tolerate longer Spanish text and large system font sizes.
- [ ] Dates, times, and numbers use locale-aware formatting.
- [ ] No critical meaning depends on an icon, color, or untranslated image text.
- [ ] Legal wording is separately approved and versioned.
- [ ] Safety/privacy promises match the actual backend behavior and operational process.
- [ ] Copy is reviewed by fluent speakers before public release.

## 11. Implementation note

Once the source repository is available, place these strings in the app's existing localization architecture rather than introducing a competing system. First inspect whether the project already uses i18next, Expo Localization, or another established solution. Preserve current keys where possible and add automated checks for missing translations.
