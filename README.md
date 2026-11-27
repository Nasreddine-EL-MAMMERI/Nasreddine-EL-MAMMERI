<div align="center">

# Nasreddine El Mammeri

**Data science projects, end to end** — SQL · predictive modelling · computer vision

📍 Nice, France · 📫 [LinkedIn](https://www.linkedin.com/in/nassreddine-elmammeri/)

</div>

---

### Hi, I'm Nasreddine 👋

I build data science projects end to end, and I document my decisions —
including the ones I discarded after testing them.

**What I work with**

- **SQL** — joins, aggregations, window functions (DuckDB, PostgreSQL)
- **Python** — pandas, scikit-learn, matplotlib
- **Machine learning** — regression, time-based validation, business metrics, clustering (KMeans, PCA)
- **Computer vision** — object detection (YOLOv8 / Ultralytics, PyTorch), TensorFlow/Keras, transfer learning and fine-tuning, OpenCV

---

### Projects

| Project | What it covers | Result |
| --- | --- | --- |
| [**ppe-detection-yolo**](https://github.com/Nasreddine-EL-MAMMERI/ppe-detection-yolo) | 6-class PPE detection on construction sites. Full pipeline: 1,330 Pascal VOC annotations converted to YOLO, stratified split, GPU training, then evaluation of the *business rule* rather than just the detector | mAP50 **0.881** on a test set opened once · **4.7 ms/image** on T4 · business rule precision **0.56** / recall **0.46** · **structural ceiling of 0.54** identified: 17 % of workers are never detected |
| [**rossmann-sales**](https://github.com/Nasreddine-EL-MAMMERI/rossmann-sales) | Sales forecasting and store segmentation on 1.1M rows, from SQL exploration to KMeans clustering | RMSPE **19.1%** on temporal validation · **0.174** private on Kaggle · **3** store profiles validated against hold-out variables |
| [**Sport-images-classification**](https://github.com/Nasreddine-EL-MAMMERI/Sport-images-classification) | 73-class sports image classification. EfficientNetB0 frozen, then partially fine-tuned — both phases compared with exact McNemar tests | **0.9355** private (frozen baseline **0.9176**) · fine-tuning worth **+0.75 pt** at **p = 0.003** · unfreezing 30 or 100 layers made no measurable difference |
| [**Image-Classifier**](https://github.com/Nasreddine-EL-MAMMERI/Image-Classifier) | CNN trained from scratch, no pretrained weights, 4 animal classes | **84.8%** on Kaggle · run-to-run noise measured at ~4 points before comparing runs |

Every one of those repos carries its decision log: what I tried, what I measured,
and what I dropped because the numbers did not support it.

The PPE project is the clearest example: a 0.881 mAP still only yields a 0.46 recall
on the actual question — *"does this worker have a helmet?"* — because 43 of the 93 real
violations involve people the detector never sees. Publishing that number rather than
hiding it is the point.

---

**En bref (français).** Je construis des projets de data science de bout en bout — SQL, modélisation prédictive, vision par ordinateur — et je documente mes choix, y compris ceux que j'ai rejetés après vérification. Quatre projets principaux : détection d'équipements de protection sur chantier (YOLOv8n, mAP50 0,881 sur un test set ouvert une seule fois, 4,7 ms par image, et une règle métier évaluée à 0,56 de précision / 0,46 de rappel, avec un plafond structurel de 0,54 identifié) ; prévision des ventes de 1 115 magasins (RMSPE 19,1 % en validation temporelle, 0,174 au classement privé Kaggle) ; classification d'images sportives en 73 classes avec un EfficientNetB0 (0,9355 au classement privé après fine-tuning partiel, contre 0,9176 avec le backbone gelé) ; et un CNN entraîné de zéro (84,8 %). Chaque dépôt contient son journal de décisions.
