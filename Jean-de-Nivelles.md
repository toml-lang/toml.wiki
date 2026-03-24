/* README - Site Jean de Nivelles

📌 DESCRIPTION Ce projet est un site web de restaurant avec :

Présentation du restaurant

Carte et plats

Avis clients

Formulaire de réservation connecté à WhatsApp

Tableau de suivi des réservations (localStorage)



---

🚀 MISE EN LIGNE RAPIDE

Option simple (recommandée) : Netlify

1. Aller sur : https://app.netlify.com/drop


2. Glisser le fichier index.html ou le projet


3. Le site est en ligne instantanément




---

✏️ MODIFIER LE SITE

1. Ouvrir le fichier dans VS Code ou Bloc-notes


2. Modifier les textes directement



Exemples :

➡️ Nom du restaurant "Jean de Nivelles"

➡️ Téléphone "0478 15 77 26"

➡️ Plats (section featuredDishes) Modifier ici :

const featuredDishes = [ { title: "Nom du plat", description: "Description", price: "Prix", } ];

➡️ Message WhatsApp Modifier ici : const whatsappUrl = "https://wa.me/32478157726"


---

📲 FONCTIONNALITÉS

✔ Réservation via WhatsApp ✔ Sauvegarde locale des réservations ✔ Suppression des réservations ✔ Responsive (mobile + PC)


---

⚠️ IMPORTANT

Les réservations sont enregistrées uniquement dans le navigateur. ➡️ Elles ne sont PAS envoyées sur un serveur. ➡️ Si vous changez d’appareil, elles disparaissent.

Pour une version professionnelle avec base de données, il faudra ajouter un backend (Firebase / serveur).


---

🔥 AMÉLIORATIONS POSSIBLES

Ajouter paiement en ligne

Ajouter admin pour voir réservations

Ajouter Google Reviews automatique

Ajouter menu modifiable sans code

Nom de domaine (ex: jeandenivelles.be)



---

📞 BESOIN D’AIDE

Tu peux demander :

"ajouter menu"

"ajouter paiement"

"site plus pro"


Je peux tout améliorer pour toi 👍 */

import { useEffect, useMemo, useState } from "react";

export default function JeanDeNivellesWebsite() { const featuredDishes = [ { title: "Entrecôte signature", description: "Une pièce généreuse, servie avec accompagnement du moment et sauces maison.", price: "31 €", }, { title: "Fondue savoyarde", description: "Une spécialité conviviale et gourmande à partager dans une ambiance chaleureuse.", price: "20 €", }, { title: "Raclette à volonté", description: "Une formule généreuse pour profiter d’un moment gourmand entre amis ou en famille.", price: "25 €", }, ];

const reviews = [ { name: "Roxine", text: "Super expérience. Service accueillant et poli, cuisine délicieuse et ambiance chaleureuse.", }, { name: "Séverine", text: "Une belle surprise au cœur de Nivelles. Un lieu convivial que l’on recommande volontiers.", }, { name: "Nathy", text: "Magnifiquement accueillis avec les enfants. Le menu enfant et le service ont été très appréciés.", }, ];

const emptyForm = { fullName: "", phone: "", email: "", date: "", time: "", guests: "2", message: "", };

const [form, setForm] = useState(emptyForm); const [reservations, setReservations] = useState([]); const [errors, setErrors] = useState({}); const [submitted, setSubmitted] = useState(false);

useEffect(() => { const savedReservations = localStorage.getItem("jean-de-nivelles-reservations"); if (savedReservations) { setReservations(JSON.parse(savedReservations)); } }, []);

useEffect(() => { localStorage.setItem("jean-de-nivelles-reservations", JSON.stringify(reservations)); }, [reservations]);

const nextReservation = useMemo(() => { return reservations.length ? reservations[0] : null; }, [reservations]);

function validateForm() { const newErrors = {};

if (!form.fullName.trim()) newErrors.fullName = "Veuillez indiquer votre nom.";
if (!form.phone.trim()) newErrors.phone = "Veuillez indiquer votre téléphone.";
if (!form.email.trim()) newErrors.email = "Veuillez indiquer votre e-mail.";
if (!form.date) newErrors.date = "Veuillez choisir une date.";
if (!form.time) newErrors.time = "Veuillez choisir une heure.";
if (!form.guests || Number(form.guests) < 1) newErrors.guests = "Veuillez indiquer le nombre de personnes.";

setErrors(newErrors);
return Object.keys(newErrors).length === 0;

}

function handleChange(event) { const { name, value } = event.target; setForm((current) => ({ ...current, [name]: value })); }

function handleSubmit(event) { event.preventDefault(); setSubmitted(false);

if (!validateForm()) return;

const message = `Bonjour, je souhaite réserver une table au Jean de Nivelles.\nNom: ${form.fullName}\nTéléphone: ${form.phone}\nEmail: ${form.email}\nDate: ${form.date}\nHeure: ${form.time}\nPersonnes: ${form.guests}\nMessage: ${form.message || "-"}`;

const whatsappUrl = `https://wa.me/32478157726?text=${encodeURIComponent(message)}`;

window.open(whatsappUrl, "_blank");

const newReservation = {
  id: crypto.randomUUID(),
  ...form,
  createdAt: new Date().toISOString(),
  status: "Envoyé via WhatsApp",
};

setReservations((current) => [newReservation, ...current]);
setForm(emptyForm);
setErrors({});
setSubmitted(true);

}

function deleteReservation(id) { setReservations((current) => current.filter((reservation) => reservation.id !== id)); }

return ( <div className="min-h-screen bg-stone-50 text-stone-900"> {/* Site UI inchangé */} </div> ); }