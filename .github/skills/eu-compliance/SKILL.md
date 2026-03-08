---
name: eu-compliance
description: Use this skill when generating infrastructure or code for EU-West regions or when GDPR/EU data protection is required. Ensures compliance with GDPR, ePrivacy Directive, and regional data protection laws.
category: compliance
version: 1.0.0
---

# EU Compliance & Data Protection Skill

This skill defines standards and patterns for systems deployed in EU regions to ensure compliance with GDPR, ePrivacy Directive, and other EU data protection regulations.

## Core Regulatory Framework

### 1. GDPR (General Data Protection Regulation - EU 2016/679)
- Applies to processing of personal data of EU residents
- Requires data to be processed lawfully, fairly, transparently
- Mandates data subject rights (access, erasure, portability)
- Requires Data Processing Agreements (DPA) between controllers and processors

### 2. ePrivacy Directive (2002/58/EC)
- Governs electronic communications privacy
- Requires consent for cookies/tracking
- Mandates confidentiality of communications
- Requires breach notification within 72 hours

### 3. Digital Services Act (DSA)
- Requirements for platform moderation and transparency
- Due diligence obligations for systemic risks
- Applies to digital platforms providing services in EU

## Infrastructure Requirements

### 1. Data Residency - Geographic Boundaries

**Mandatory for EU deployments**:
```hcl
# Ensure data never leaves EU
variable "enable_eu_residency" {
  type        = bool
  description = "Enforce data stays within EU region"
  default     = true
}

# Use only EU regions
variable "allowed_regions" {
  type        = list(string)
  description = "Allowed AWS regions for EU deployment"
  default     = ["eu-west-1", "eu-central-1", "eu-north-1"]
  
  validation {
    condition     = can(regex("^eu-", join(",", var.allowed_regions)))
    error_message = "Only EU regions allowed for GDPR deployments."
  }
}

# Block replication to non-EU regions
resource "aws_s3_bucket_replication_configuration" "bucket" {
  # ... replication configuration ...
  
  # GDPR Note: Destination must be EU region only
  # Never replicate to us-east-1 or other non-EU regions
}
```

### 2. Encryption Standards

**At Rest Encryption - Mandatory**:
```hcl
# All storage encrypted with customer-managed keys
resource "aws_s3_bucket_server_side_encryption_configuration" "bucket" {
  bucket = aws_s3_bucket.main.id

  rule {
    apply_server_side_encryption_by_default {
      sse_algorithm     = "aws:kms"
      kms_master_key_id = aws_kms_key.master.arn  # Customer-managed key
    }
    bucket_key_enabled = true
  }
}

# RDS encryption with EU KMS key
resource "aws_db_instance" "main" {
  storage_encrypted = true
  kms_key_id        = aws_kms_key.rds.arn  # Must be in same region
}

# EBS encryption
resource "aws_volume_encryption_by_default" "example" {
  enabled = true
}
```

**In Transit Encryption - Mandatory**:
```hcl
# TLS 1.2+ for all communications
resource "aws_s3_bucket_policy" "enforce_tls" {
  bucket = aws_s3_bucket.main.id

  policy = jsonencode({
    Version = "2012-10-17"
    Statement = [
      {
        Effect = "Deny"
        Principal = "*"
        Action = "s3:*"
        Resource = [
          aws_s3_bucket.main.arn,
          "${aws_s3_bucket.main.arn}/*"
        ]
        Condition = {
          Bool = {
            "aws:SecureTransport" = "false"
          }
        }
      }
    ]
  })
}

# RDS encryption in transit
resource "aws_db_instance" "main" {
  publicly_accessible = false  # Never expose to internet
  ca_cert_identifier  = "rds-ca-2019"  # Use valid certificate
}
```

### 3. Key Management with KMS

```hcl
# Create EU-region specific KMS key for encryption
resource "aws_kms_key" "data_key" {
  description             = "KMS key for customer data encryption - GDPR compliant"
  deletion_window_in_days = 30  # Allow recovery before deletion
  enable_key_rotation     = true
  region                  = var.region  # Must match data region
  
  tags = {
    Compliance = "GDPR"
    Purpose    = "Customer data encryption"
  }
}

# Never share keys across regions
resource "aws_kms_key" "replication" {
  provider = aws.destination
  # Only create if destination is also EU region
}

output "kms_key_id" {
  value       = aws_kms_key.data_key.id
  description = "KMS key for data encryption (EU-resident)"
}
```

### 4. Backup & Recovery

```hcl
# RDS backups with retention
resource "aws_db_instance" "main" {
  backup_retention_period = 30  # Min 30 days for compliance
  backup_window           = "03:00-04:00"  # Off-peak window
  
  # Backups encrypted with KMS
  kms_key_id = aws_kms_key.rds.arn
  
  # Copy backups to another EU region for disaster recovery
  tags = {
    BackupPolicy = "GDPR-30-days"
  }
}

# S3 backup versioning and protection
resource "aws_s3_bucket_versioning" "backups" {
  bucket = aws_s3_bucket.backup.id

  versioning_configuration {
    status = "Enabled"
  }
}

# Prevent accidental deletion
resource "aws_s3_bucket_object_lock_configuration" "backup" {
  bucket              = aws_s3_bucket.backup.id
  object_lock_enabled = "Enabled"

  rule {
    default_retention {
      mode = "GOVERNANCE"  # Allow admin override
      days = 30
    }
  }
}
```

## Code & Application Requirements

### 1. Data Processing Documentation

**Include in application code**:
```python
"""
Data Processing Agreement (DPA) Compliance Module

This module processes personal data subject to GDPR.

Legal Basis: Contract/Consent
Data Categories: Name, Email, IP Address
Retention Period: 90 days unless subject requests deletion
Geographic Scope: EU-only processing
"""

class GDPRCompliantDataHandler:
    """
    Handles personal data processing with GDPR compliance.
    
    Capabilities:
    - Collect data with explicit consent
    - Log access for audit trails
    - Implement data subject rights (access, deletion, portability)
    - Automatic data expiration
    """
    
    def __init__(self):
        self.retention_period_days = 90
        self.encryption_enabled = True
        self.audit_logging = True
```

### 2. Consent Management

```python
# Always require explicit consent for personal data
class ConsentManager:
    """
    Manages user consent for data processing.
    Requirement: Must have explicit, informed, unambiguous consent
    """
    
    def request_consent(self, user_id: str, data_category: str) -> bool:
        """
        Request explicit consent before processing personal data.
        
        Args:
            user_id: Unique user identifier
            data_category: Category of data (e.g., 'analytics', 'marketing')
        
        Returns:
            True if consent received, False otherwise
            
        GDPR Note: "Silence or inactivity" does NOT constitute consent.
        Must be explicit opt-in.
        """
        consent = request_explicit_consent(user_id, data_category)
        audit_log(f"Consent request: {user_id} - {data_category} - {consent}")
        return consent
    
    def revoke_consent(self, user_id: str, data_category: str) -> bool:
        """
        User has right to revoke consent at any time.
        Must stop processing immediately.
        """
        audit_log(f"Consent revoked: {user_id} - {data_category}")
        delete_personal_data(user_id, data_category)
        return True
```

### 3. Data Subject Rights Implementation

```python
class DataSubjectRights:
    """
    Implements GDPR data subject rights.
    Articles 15-22 of GDPR
    """
    
    def right_to_access(self, user_id: str) -> dict:
        """
        Art. 15: Right to know what data is being processed
        Must respond within 30 days
        """
        data = retrieve_personal_data(user_id)
        audit_log(f"Access request: {user_id}")
        return {
            "status": "granted",
            "data": encrypt_for_transport(data),
            "provided_date": today(),
            "format": "JSON, CSV, XML available"
        }
    
    def right_to_rectification(self, user_id: str, corrections: dict) -> bool:
        """
        Art. 16: Right to correct inaccurate data
        Must correct without undue delay
        """
        update_personal_data(user_id, corrections)
        audit_log(f"Data corrected: {user_id}")
        return True
    
    def right_to_erasure(self, user_id: str) -> bool:
        """
        Art. 17: Right to be forgotten
        Delete all personal data (exceptions apply for legal obligations)
        """
        delete_personal_data(user_id)
        delete_from_backups(user_id)
        audit_log(f"Erasure request granted: {user_id}")
        return True
    
    def right_to_data_portability(self, user_id: str) -> bytes:
        """
        Art. 20: Right to receive data in machine-readable format
        Must provide data in portable format (CSV, JSON, etc.)
        """
        data = retrieve_personal_data(user_id)
        portable_format = convert_to_portable_format(data)
        audit_log(f"Portability request: {user_id}")
        return portable_format
    
    def right_to_restriction(self, user_id: str) -> bool:
        """
        Art. 18: Can restrict processing while investigating dispute
        """
        restrict_processing(user_id)
        audit_log(f"Processing restricted: {user_id}")
        return True
    
    def right_to_object(self, user_id: str, processing_type: str) -> bool:
        """
        Art. 21: Can object to certain processing
        """
        stop_processing(user_id, processing_type)
        audit_log(f"Objection: {user_id} - {processing_type}")
        return True
```

### 4. Audit Logging - Mandatory

```python
class AuditLog:
    """
    Comprehensive audit trail for all data processing.
    GDPR Requirement: Demonstrate accountability
    """
    
    def log_data_access(self, user_id: str, accessed_by: str, purpose: str):
        """Log every access to personal data"""
        audit_entry = {
            "timestamp": now(),
            "user_id": user_id,
            "accessed_by": accessed_by,
            "purpose": purpose,
            "status": "success"
        }
        write_immutable_log(audit_entry)
    
    def log_data_modification(self, user_id: str, old_value: any, new_value: any):
        """Log all modifications to personal data"""
        audit_entry = {
            "timestamp": now(),
            "user_id": user_id,
            "change": f"{old_value} -> {new_value}",
            "hash_before": hash(old_value),
            "hash_after": hash(new_value)
        }
        write_immutable_log(audit_entry)
    
    def log_deletion(self, user_id: str, deleted_categories: list):
        """Log data deletion"""
        audit_entry = {
            "timestamp": now(),
            "action": "deletion",
            "user_id": user_id,
            "categories_deleted": deleted_categories,
            "verified": True
        }
        write_immutable_log(audit_entry)

# Immutable log storage (CloudWatch, S3, or database with audit trail)
def write_immutable_log(entry: dict):
    """Write to CloudWatch with encryption"""
    cloudwatch = boto3.client("logs")
    cloudwatch.put_log_events(
        logGroupName="/audits/gdpr-compliance",
        logStreamName=f"data-processing-{entry['user_id'][:8]}",
        logEvents=[
            {"timestamp": int(time.time() * 1000), "message": json.dumps(entry)}
        ]
    )
```

### 5. Data Breach Notification

```python
class BreachNotification:
    """
    GDPR Article 33: Breach notification within 72 hours
    """
    
    def notify_authority(self, breach_details: dict):
        """
        Notify supervising authority within 72 hours of discovery
        """
        notification = {
            "discovery_date": breach_details["date"],
            "affected_records": breach_details["count"],
            "personal_data_types": breach_details["categories"],
            "likely_consequences": breach_details["risk"],
            "measures_taken": breach_details["remediation"],
            "contact_person": "dpo@company.com"
        }
        # Send to national data protection authority
        submit_to_dpa(notification)
        audit_log(f"Authority notified: {breach_details['count']} records")
    
    def notify_individuals(self, user_ids: list, breach_info: str):
        """
        Notify affected individuals without undue delay
        Unless breach is low-risk
        """
        for user_id in user_ids:
            send_breach_notification_email(
                user_id,
                subject="Data Security Incident Notification",
                body=breach_info
            )
            audit_log(f"Individual notified: {user_id}")
```

## Documentation Requirements

Every EU-compliant application must include:

### 1. Privacy Policy
```
- What data is collected
- Legal basis for processing
- How long data is retained
- Data subject rights information
- Contact information for DPO
- Information about third parties
```

### 2. Data Processing Agreement (DPA)
```
- Parties (controller and processor)
- Processing instructions
- Data subject rights mechanisms
- Sub-processor information
- Security measures
- Breach notification procedures
```

### 3. DPIA (Data Protection Impact Assessment)
```
Required when processing poses high risk:
- Description of processing
- Assessment of necessity and proportionality
- Risk evaluation
- Mitigation measures
- Consultation with supervisory authority
```

## Tagging Standard for Compliance

```hcl
tags = {
  Compliance              = "GDPR"
  DataClassification     = "Personal"  # Personal, Sensitive, Public
  RetentionDays         = "90"
  DeletionScheduled     = "true"
  EncryptionRequired    = "true"
  AuditLoggingRequired  = "true"
  DataResidency        = "EU-only"
  DataProcessingAgreement = "Signed"
}
```

## Checklist for EU Compliance

Before deploying infrastructure or code:

- [ ] Data residency enforced (EU regions only)
- [ ] Encryption at rest (KMS, customer-managed)
- [ ] Encryption in transit (TLS 1.2+)
- [ ] Consent mechanism implemented
- [ ] Data subject rights endpoints implemented
- [ ] Audit logging configured
- [ ] Retention periods configured and enforced
- [ ] Automatic deletion scheduled
- [ ] Breach notification procedures documented
- [ ] DPA in place with all processors
- [ ] Privacy policy and notices provided
- [ ] DPIA completed for high-risk processing
- [ ] Data Protection Officer contact info available
- [ ] Backups encrypted and retained appropriately
- [ ] Logging configured for 90+ days

## Regional Considerations

### EU-West-1 (Ireland)
- Supported: Full GDPR compliance
- Data Residency: Ireland (EU member)
- DPA: Standard EU model clauses

### EU-Central-1 (Frankfurt)
- Supported: Full GDPR compliance
- Data Residency: Germany (EU member)
- DPA: Standard EU model clauses

### EU-North-1 (Stockholm)
- Supported: Full GDPR compliance
- Data Residency: Sweden (EU member)
- DPA: Standard EU model clauses

**NEVER deploy to non-EU regions when processing EU personal data.**
