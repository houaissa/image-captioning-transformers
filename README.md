# Automatic Image Captioning with Transformers

Génération automatique de légendes d'images combinant Vision (CNN) et NLP (Transformer encoder-decoder).

## 🎯 Objectif

Développer un modèle multimodal capable de générer des descriptions textuelles cohérentes et naturelles à partir d'images, en utilisant :
- **Vision** : Extraction features visuelles (EfficientNetB0)
- **NLP** : Génération séquentielle de texte (Transformer)

## 📊 Dataset : Flickr30k

**Caractéristiques :**
- 31,000 images Flickr
- 5 légendes/image (rédigées par humains)
- Contextes variés : personnes, animaux, scènes urbaines, paysages

**Split :**
| Set | Images |
|-----|--------|
| Train | 29,000 |
| Validation | 1,000 |
| Test | 1,000 |

**Prétraitement :**
- Images redimensionnées : 299×299 pixels
- Séquences texte : max 24 tokens
- Vocabulaire : 13,000 mots

## 🏗️ Architecture Modèle

### Pipeline Complet
