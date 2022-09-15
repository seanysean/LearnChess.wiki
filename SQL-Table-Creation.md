```sql
CREATE TABLE `notifications` (
  `id` int(10) UNSIGNED NOT NULL,
  `message` tinytext NOT NULL,
  `to_id` int(10) UNSIGNED NOT NULL,
  `icon` tinytext NOT NULL,
  `unread` enum('0','1') NOT NULL DEFAULT '1'
) ENGINE=InnoDB DEFAULT CHARSET=utf8;

CREATE TABLE `puzzles_approved` (
  `id` int(11) NOT NULL,
  `pgn` tinytext NOT NULL,
  `fen` tinytext NOT NULL,
  `author_id` int(10) UNSIGNED NOT NULL,
  `trophies` int(11) NOT NULL,
  `removed` enum('0','1') NOT NULL DEFAULT '0',
  `rating` decimal(6,2) UNSIGNED NOT NULL DEFAULT '1500.00'
) ENGINE=InnoDB DEFAULT CHARSET=utf8;

CREATE TABLE `puzzles_history` (
  `id` int(10) UNSIGNED NOT NULL,
  `user` int(10) UNSIGNED NOT NULL,
  `puzzle` int(10) UNSIGNED NOT NULL,
  `rating` smallint(6) NOT NULL,
  `rating_diff` tinyint(4) NOT NULL,
  `date` varchar(255) NOT NULL DEFAULT '0000-00-00 00:00:00',
  `profile` enum('0','1') NOT NULL
) ENGINE=InnoDB DEFAULT CHARSET=utf8;

CREATE TABLE `puzzles_to_review` (
  `id` int(11) NOT NULL,
  `pgn` tinytext NOT NULL,
  `fen` tinytext NOT NULL,
  `author_id` int(10) UNSIGNED NOT NULL
) ENGINE=InnoDB DEFAULT CHARSET=utf8;

CREATE TABLE `users` (
  `id` int(11) UNSIGNED NOT NULL,
  `username` tinytext COLLATE utf8_unicode_ci NOT NULL,
  `active` enum('0','1') COLLATE utf8_unicode_ci NOT NULL DEFAULT '1',
  `password` tinytext COLLATE utf8_unicode_ci NOT NULL,
  `about` text COLLATE utf8_unicode_ci NOT NULL,
  `created` timestamp NOT NULL DEFAULT CURRENT_TIMESTAMP,
  `last_active` varchar(255) COLLATE utf8_unicode_ci NOT NULL DEFAULT '0000-00-00 00:00:00',
  `views` int(10) UNSIGNED NOT NULL,
  `name` tinytext COLLATE utf8_unicode_ci NOT NULL,
  `lichess` tinytext COLLATE utf8_unicode_ci NOT NULL,
  `chesscom` tinytext COLLATE utf8_unicode_ci NOT NULL,
  `permissions` varchar(2) COLLATE utf8_unicode_ci NOT NULL DEFAULT '00',
  `online` enum('0','1') COLLATE utf8_unicode_ci NOT NULL,
  `coordinates` tinyint(3) UNSIGNED NOT NULL,
  `rating` decimal(6,2) UNSIGNED NOT NULL DEFAULT '1500.00',
  `nextpuzzle` int(10) UNSIGNED NOT NULL DEFAULT '1',
  `updated_history` enum('0','1') COLLATE utf8_unicode_ci NOT NULL DEFAULT '0'
) ENGINE=InnoDB DEFAULT CHARSET=utf8 COLLATE=utf8_unicode_ci;

ALTER TABLE `notifications`
  ADD PRIMARY KEY (`id`);

ALTER TABLE `puzzles_approved`
  ADD PRIMARY KEY (`id`);

ALTER TABLE `puzzles_history`
  ADD PRIMARY KEY (`id`);

ALTER TABLE `puzzles_to_review`
  ADD PRIMARY KEY (`id`);

ALTER TABLE `users`
  ADD PRIMARY KEY (`id`);

ALTER TABLE `notifications`
  MODIFY `id` int(10) UNSIGNED NOT NULL AUTO_INCREMENT, AUTO_INCREMENT=1;

ALTER TABLE `puzzles_approved`
  MODIFY `id` int(11) NOT NULL AUTO_INCREMENT, AUTO_INCREMENT=1;

ALTER TABLE `puzzles_history`
  MODIFY `id` int(10) UNSIGNED NOT NULL AUTO_INCREMENT, AUTO_INCREMENT=1;

ALTER TABLE `puzzles_to_review`
  MODIFY `id` int(11) NOT NULL AUTO_INCREMENT, AUTO_INCREMENT=1;

ALTER TABLE `users`
  MODIFY `id` int(11) UNSIGNED NOT NULL AUTO_INCREMENT, AUTO_INCREMENT=1;

ALTER TABLE `users` ADD `email` TINYTEXT NULL DEFAULT NULL AFTER `updated_history`;

ALTER TABLE `users` CHANGE `permissions` `permissions` JSON NOT NULL DEFAULT '{\"edit_account\":false,\"puzzle_review\":false}}';

ALTER TABLE `users` ADD `settings` JSON NOT NULL DEFAULT '{}' AFTER `email`;

ALTER TABLE `puzzles_to_review` ADD `explanation` TINYTEXT NOT NULL AFTER `author_id`;

ALTER TABLE `puzzles_approved` ADD `explanation` TINYTEXT NOT NULL AFTER `author_id`;
```