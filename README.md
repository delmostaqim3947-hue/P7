"""utils.py - Fonctions utilitaires pour la gestion des notes et du calcul de prix."""

# Constante globale
TAUX_TVA = 0.2  # 20 %
SEUIL_ADMISSION = 10

def moyenne(notes):
    """Renvoie la moyenne d'une liste de notes (0 si liste vide)."""
    if not notes:
        return 0
    return sum(notes) / len(notes)

def est_admis(note, seuil=SEUIL_ADMISSION):
    """Retourne True si la note est >= au seuil (par défaut 10)."""
    return note >= seuil

def prix_ttc(prix_ht, taux=TAUX_TVA):
    """Applique un taux de TVA pour obtenir un prix TTC."""
    return prix_ht * (1 + taux)

def formater_rapport(notes):
    """Construit une petite chaîne de rapport à partir d'une liste de notes."""
    moyenne_classe = moyenne(notes)
    notes_valides = [note for note in notes if est_admis(note)]
    
    lignes = [
        "=== Rapport des notes ===",
        f"Notes : {notes}",
        f"Moyenne : {moyenne_classe:.2f}",
        f"Nombre d'étudiants admis : {len(notes_valides)}"
    ]
    return "\n".join(lignes)

# Bloc de test interne (ne s'exécute que si on lance utils.py)
if __name__ == "__main__":
    print("--- Tests rapides de utils.py ---")
    print(f"Test moyenne [10, 12, 14] : {moyenne([10, 12, 14])}")
    print(f"Test admission 11 : {est_admis(11)}")
    import utils
from utils import moyenne, est_admis # Import ciblé pour l'exemple

def main():
    # Données de test
    notes = [12, 9, 15, 8, 17, 13, 19, 10]
    prix_ht = 100

    # 1. Utilisation via import complet
    rapport = utils.formater_rapport(notes)
    print(rapport)

    print("\n" + "-"*25 + "\n")

    # 2. Utilisation via import ciblé
    m = moyenne(notes)
    print(f"Moyenne calculée (from import) : {m:.2f}")

    # 3. Utilisation des constantes et calcul de prix
    p_ttc = utils.prix_ttc(prix_ht)
    taux_aff = utils.TAUX_TVA * 100
    print(f"Prix TTC pour {prix_ht}€ HT (taux {taux_aff:.0f}%) : {p_ttc:.2f}€")

    # 4. Exemple de test d'admission
    note_test = 11
    print(f"L'élève avec {note_test} est-il admis ? {est_admis(note_test)}")

if __name__ == "__main__":
    print("Exécution depuis app.py")
    main()
