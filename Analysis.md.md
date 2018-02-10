#FURPS+

##FUNCTIONAL REQUIREMENTS

· Authentication: Users should be authenticated for most service utilization (usage of two factor authentication).

· Browser Access: Users should be able to access the system through a Internet Browser.

· Information Privacy: Traffic must be encrypted between services to ensure sensitive information does not leak.

· Monitoring: Services and components should be monitored to detect sensitive information leak and ensure system correct functionality.

##USABILITY

· Good Coding Practices: Good practices should be used to avoid confusing situations for the end-user.

##RELIABILITY

· System should be modular to minimize service impact in case of component failure.

##PERFORMANCE

· Good Practices (Performance wise): Should be adopted to maximize system performance and minimize over time performance loss.

##SUPPORTABILITY

· N/A

(+)

##DESIGN CONSTRAINTS

· Cloud Deployment: This API should be deployed into Azure cloud application services.

· Other APIs Integration: Integrate only properly tested and certified APIs with this system to minimize probability of failures in dependencies.

· Current ARQSI API Integration: Integrate this system with previous ARQSI iterations.

· Single Page Application: This API should be developed as a Single Page Application.

· Web API Deployment: As previous iterations, this API should be developed considering Web API good practices and patterns. 

---

#Glossary

**Drug**: Known chemical substance which is the active ingredient of a medicine.

**Fill**: Act of registering a delivered quantity of prescribed medicine.

**Medical Receipt**: Health care program in the form of instructions that govern the plan of care for a patient.

**Medicine**: Pharmaceutical drug used to diagnose, cure, treat, or prevent disease.

**Package Leaflet**: Information set about a medicine that must be contained in the medical receipt.

**Posology**: The way of consuming a medicine. That is, the amount to consume, the technique, the interval of time and the period (e.g. 10mg, oral, each 12 hours during 7 days).

**Prescription**: The usage orientations of a medicine. An entry in the medical receipt.

**Presentation**: The information about a prescribed medicine. That is, the form of consuming the medicine, the concentration, the quantity, etc.

**Comment**: A comment that the physician can submit to a presentation.

**Order**: The request of a specific item/medicine, made by a pharmacy to a supplies provider.

**Provider**: the entity that supplies medicines to pharmacies.

**Pharmacy**: where patient gets medical receipts.

**Location**: location by latitude and longitude.

**Stock**: amount of existing medicines in each moment in a given pharmacy.

**Activity Log**: record of all transactions in a pharmacy.

**Order Request**: order for a medicine when the stock this below the limit.

**Restock**: increasing the amount available of a drug.

**Sale**: decreasing the available amount of a drug. 

---

#Matching Table

EN | PT
---|---
Drug | Fármaco
Medical Receipt | Receita Médica
Medicine | Medicamento
Package | Leaflet Bula
Posology | Posologia
Prescription | Prescrição
Presentation | Apresentação
Fill | Aviar
Comment | Comentário
Order | Encomenda
Provider | Fornecedor
Pharmacy | Farmácia
Location | Localização
Activity Log | Registo de atividade
Order Request | Pedido de Encomenda
Restock | Reposição de Stock de Stock 


[Back to Documentation](Documentation.md)