# eventhub-gitops

מקור האמת למה שרץ באשכול. ArgoCD קורא את הריפו הזה כל דקה ומעדכן את האשכול בהתאם. קוד האפליקציה, התשתית וההסבר המלא נמצאים ב-[eventhub-app](https://github.com/MichaelKulikovsky/eventhub-app).

## מה יש כאן

| קובץ | תפקיד |
|---|---|
| `k8s/web.yaml`, `k8s/api.yaml` | ‏Deployment ו-Service לכל שירות, שני עותקים, בדיקות על `/health` ומגבלות משאבים |
| `k8s/db.yaml` | ‏MongoDB כ-StatefulSet, עם דיסק קבוע שנשאר גם כשה-pod מתחלף |
| `k8s/ingress.yaml` | חושף החוצה את האתר בלבד |
| `k8s/configmap.yaml` | הגדרות שאינן סודיות |
| `k8s/secret.example.yaml` | דוגמה למבנה ה-Secret. לא מותקן באשכול |
| `k8s/backup-cronjob.yaml` | גיבוי ל-S3 בכל לילה ב-02:00 |
| `k8s/kustomization.yaml` | רשימת הקבצים, והגרסה של כל image |
| `argocd/application.yaml` | מחבר את ArgoCD לריפו, עם סנכרון אוטומטי ו-self-heal |

## איך גרסה חדשה עולה

1. ‏push ל-`main` ב-`eventhub-app` מפעיל את ה-pipeline.
2. ה-pipeline דוחף images ל-ECR, ועושה כאן commit שמחליף את התגיות ב-`kustomization.yaml`.
3. ‏ArgoCD רואה את ה-commit ומחליף את ה-pods בהדרגה, בלי השבתה.

חזרה לגרסה קודמת: `git revert` ל-commit של הגרסה.

## סודות

הריפו ציבורי ואין בו סיסמאות. ה-Secret ‏`eventhub-secrets` וה-ConfigMap ‏`eventhub-aws` (שם הדלי והאזור) נוצרים על השרת על ידי Ansible, ולכן ArgoCD לא נוגע בהם.

## פקודות שימושיות

```bash
kubectl kustomize k8s                                                      # מה יותקן
kubectl -n argocd get application eventhub                                 # מצב הסנכרון
kubectl -n eventhub get pods
kubectl -n eventhub create job --from=cronjob/backup backup-manual         # גיבוי עכשיו
```
