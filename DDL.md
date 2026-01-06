
## m_balance

```
CREATE TABLE `m_balance` (
  `id` bigint(20) unsigned NOT NULL AUTO_INCREMENT,
  `amount` int(11) NOT NULL,
  `item` varchar(50) DEFAULT NULL,
  `kind_element_id` bigint(20) unsigned NOT NULL,
  `purpose_element_id` bigint(20) unsigned NOT NULL,
  `place_element_id` bigint(20) unsigned NOT NULL,
  `date` date NOT NULL,
  `created_at` timestamp NULL DEFAULT NULL,
  `updated_at` timestamp NULL DEFAULT NULL,
  PRIMARY KEY (`id`),
  KEY `m_balance_kind_element_id_foreign` (`kind_element_id`),
  KEY `m_balance_purpose_element_id_foreign` (`purpose_element_id`),
  KEY `m_balance_place_element_id_foreign` (`place_element_id`),
  CONSTRAINT `m_balance_kind_element_id_foreign` FOREIGN KEY (`kind_element_id`) REFERENCES `m_kind_element` (`id`),
  CONSTRAINT `m_balance_place_element_id_foreign` FOREIGN KEY (`place_element_id`) REFERENCES `m_place_element` (`id`),
  CONSTRAINT `m_balance_purpose_element_id_foreign` FOREIGN KEY (`purpose_element_id`) REFERENCES `m_purpose_element` (`id`)
) ENGINE=InnoDB AUTO_INCREMENT=22936 DEFAULT CHARSET=utf8mb4 COLLATE=utf8mb4_bin;
```

## m_kind_category

```
CREATE TABLE `m_kind_category` (
  `id` bigint(20) unsigned NOT NULL AUTO_INCREMENT,
  `name` varchar(20) DEFAULT NULL,
  `description` varchar(20) DEFAULT NULL,
  `created_at` timestamp NULL DEFAULT NULL,
  `updated_at` timestamp NULL DEFAULT NULL,
  PRIMARY KEY (`id`),
  UNIQUE KEY `m_kind_category_name_unique` (`name`)
) ENGINE=InnoDB AUTO_INCREMENT=21 DEFAULT CHARSET=utf8mb4 COLLATE=utf8mb4_bin;
```

## m_purpose_category

```
CREATE TABLE `m_purpose_category` (
  `id` bigint(20) unsigned NOT NULL AUTO_INCREMENT,
  `name` varchar(20) DEFAULT NULL,
  `description` varchar(20) DEFAULT NULL,
  `created_at` timestamp NULL DEFAULT NULL,
  `updated_at` timestamp NULL DEFAULT NULL,
  PRIMARY KEY (`id`),
  UNIQUE KEY `m_purpose_category_name_unique` (`name`)
) ENGINE=InnoDB AUTO_INCREMENT=25 DEFAULT CHARSET=utf8mb4 COLLATE=utf8mb4_bin;
```

## m_place_category

```
CREATE TABLE `m_place_category` (
  `id` bigint(20) unsigned NOT NULL AUTO_INCREMENT,
  `name` varchar(20) DEFAULT NULL,
  `description` varchar(20) DEFAULT NULL,
  `created_at` timestamp NULL DEFAULT NULL,
  `updated_at` timestamp NULL DEFAULT NULL,
  PRIMARY KEY (`id`),
  UNIQUE KEY `m_place_category_name_unique` (`name`)
) ENGINE=InnoDB AUTO_INCREMENT=11 DEFAULT CHARSET=utf8mb4 COLLATE=utf8mb4_bin;
```

## m_kind_element

```
CREATE TABLE `m_kind_element` (
  `id` bigint(20) unsigned NOT NULL AUTO_INCREMENT,
  `name` varchar(20) DEFAULT NULL,
  `description` varchar(20) DEFAULT NULL,
  `priority` int(11) DEFAULT 0,
  `category_id` bigint(20) unsigned NOT NULL,
  `created_at` timestamp NULL DEFAULT NULL,
  `updated_at` timestamp NULL DEFAULT NULL,
  PRIMARY KEY (`id`),
  UNIQUE KEY `m_kind_element_name_unique` (`name`),
  KEY `m_kind_element_category_id_foreign` (`category_id`),
  CONSTRAINT `m_kind_element_category_id_foreign` FOREIGN KEY (`category_id`) REFERENCES `m_kind_category` (`id`)
) ENGINE=InnoDB AUTO_INCREMENT=76 DEFAULT CHARSET=utf8mb4 COLLATE=utf8mb4_bin;
```

## m_purpose_element

```
CREATE TABLE `m_purpose_element` (
  `id` bigint(20) unsigned NOT NULL AUTO_INCREMENT,
  `name` varchar(20) DEFAULT NULL,
  `description` varchar(20) DEFAULT NULL,
  `priority` int(11) DEFAULT 0,
  `category_id` bigint(20) unsigned NOT NULL,
  `created_at` timestamp NULL DEFAULT NULL,
  `updated_at` timestamp NULL DEFAULT NULL,
  PRIMARY KEY (`id`),
  UNIQUE KEY `m_purpose_element_name_unique` (`name`),
  KEY `m_purpose_element_category_id_foreign` (`category_id`),
  CONSTRAINT `m_purpose_element_category_id_foreign` FOREIGN KEY (`category_id`) REFERENCES `m_purpose_category` (`id`)
) ENGINE=InnoDB AUTO_INCREMENT=126 DEFAULT CHARSET=utf8mb4 COLLATE=utf8mb4_bin;
```

## m_place_element

```
CREATE TABLE `m_place_element` (
  `id` bigint(20) unsigned NOT NULL AUTO_INCREMENT,
  `name` varchar(20) DEFAULT NULL,
  `description` varchar(20) DEFAULT NULL,
  `priority` int(11) DEFAULT 0,
  `category_id` bigint(20) unsigned NOT NULL,
  `created_at` timestamp NULL DEFAULT NULL,
  `updated_at` timestamp NULL DEFAULT NULL,
  PRIMARY KEY (`id`),
  UNIQUE KEY `m_place_element_name_unique` (`name`),
  KEY `m_place_element_category_id_foreign` (`category_id`),
  CONSTRAINT `m_place_element_category_id_foreign` FOREIGN KEY (`category_id`) REFERENCES `m_place_category` (`id`)
) ENGINE=InnoDB AUTO_INCREMENT=53 DEFAULT CHARSET=utf8mb4 COLLATE=utf8mb4_bin;
```

## m_fixed_balance

```
CREATE TABLE `m_fixed_balance` (
  `id` bigint(20) unsigned NOT NULL AUTO_INCREMENT,
  `amount` int(11) NOT NULL,
  `item` varchar(50) NOT NULL,
  `kind_element_id` bigint(20) unsigned NOT NULL,
  `purpose_element_id` bigint(20) unsigned NOT NULL,
  `place_element_id` bigint(20) unsigned NOT NULL,
  PRIMARY KEY (`id`),
  KEY `idx_kind_element_id` (`kind_element_id`),
  KEY `idx_purpose_element_id` (`purpose_element_id`),
  KEY `idx_place_element_id` (`place_element_id`),
  CONSTRAINT `fk_m_fixed_balance_kind_element` FOREIGN KEY (`kind_element_id`) REFERENCES `m_kind_element` (`id`) ON UPDATE CASCADE,
  CONSTRAINT `fk_m_fixed_balance_place_element` FOREIGN KEY (`place_element_id`) REFERENCES `m_place_element` (`id`) ON UPDATE CASCADE,
  CONSTRAINT `fk_m_fixed_balance_urpose_element` FOREIGN KEY (`purpose_element_id`) REFERENCES `m_purpose_element` (`id`) ON UPDATE CASCADE
) ENGINE=InnoDB AUTO_INCREMENT=20 DEFAULT CHARSET=utf8mb4 COLLATE=utf8mb4_bin;
```

## r_check_place_sum

```
CREATE TABLE `r_check_place_sum` (
  `id` bigint(20) unsigned NOT NULL AUTO_INCREMENT,
  `sum` int(11) NOT NULL,
  `place_element_id` bigint(20) unsigned NOT NULL,
  `date` date NOT NULL,
  PRIMARY KEY (`id`),
  KEY `m_balance_place_element_id_foreign` (`place_element_id`),
  CONSTRAINT `r_check_place_sum_place_element_id_foreign` FOREIGN KEY (`place_element_id`) REFERENCES `m_place_element` (`id`)
) ENGINE=InnoDB AUTO_INCREMENT=29 DEFAULT CHARSET=utf8mb4 COLLATE=utf8mb4_bin;
```
