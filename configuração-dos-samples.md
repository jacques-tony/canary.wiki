INSERT INTO `accounts` (`id`, `name`, `password`, `email`, `created`, `rlname`, `location`, `country`, `web_lastlogin`, `web_flags`, `email_hash`, `email_new`, `email_new_time`, `email_code`, `email_next`, `premium_points`, `email_verified`, `key`, `premdays`, `premdays_purchased`, `lastday`, `type`, `coins`, `coins_transferable`, `tournament_coins`, `creation`, `recruiter`, `vote`) VALUES
(1, 'god', 'c04c203894f01ce477b9c10d20ab25845c7206f8', '@gowwdds', 0, '', '', '', 0, 0, '', '', 0, '', 0, 0, 0, '', 0, 0, 0, 5, 0, 0, 0, 1691183810, 0, 0);
COMMIT;


INSERT INTO `players` (`id`, `name`, `group_id`, `account_id`, `level`, `vocation`, `health`, `healthmax`, `experience`, `lookbody`, `lookfeet`, `lookhead`, `looklegs`, `looktype`, `lookaddons`, `maglevel`, `mana`, `manamax`, `manaspent`, `soul`, `town_id`, `posx`, `posy`, `posz`, `conditions`, `cap`, `sex`, `lastlogin`, `lastip`, `save`, `skull`, `skulltime`, `lastlogout`, `blessings`, `blessings1`, `blessings2`, `blessings3`, `blessings4`, `blessings5`, `blessings6`, `blessings7`, `blessings8`, `onlinetime`, `deletion`, `balance`, `offlinetraining_time`, `offlinetraining_skill`, `stamina`, `skill_fist`, `skill_fist_tries`, `skill_club`, `skill_club_tries`, `skill_sword`, `skill_sword_tries`, `skill_axe`, `skill_axe_tries`, `skill_dist`, `skill_dist_tries`, `skill_shielding`, `skill_shielding_tries`, `skill_fishing`, `skill_fishing_tries`, `skill_critical_hit_chance`, `skill_critical_hit_chance_tries`, `skill_critical_hit_damage`, `skill_critical_hit_damage_tries`, `skill_life_leech_chance`, `skill_life_leech_chance_tries`, `skill_life_leech_amount`, `skill_life_leech_amount_tries`, `skill_mana_leech_chance`, `skill_mana_leech_chance_tries`, `skill_mana_leech_amount`, `skill_mana_leech_amount_tries`, `skill_criticalhit_chance`, `skill_criticalhit_damage`, `skill_lifeleech_chance`, `skill_lifeleech_amount`, `skill_manaleech_chance`, `skill_manaleech_amount`, `manashield`, `max_manashield`, `xpboost_stamina`, `xpboost_value`, `marriage_status`, `marriage_spouse`, `bonus_rerolls`, `prey_wildcard`, `task_points`, `quickloot_fallback`, `lookmountbody`, `lookmountfeet`, `lookmounthead`, `lookmountlegs`, `lookfamiliarstype`, `isreward`, `istutorial`, `ismain`, `forge_dusts`, `forge_dust_level`, `randomize_mount`, `boss_points`, `created`, `hidden`, `comment`, `guild_time_accept`) VALUES
(1, 'Rook Sample', 1, 1, 2, 0, 155, 155, 100, 113, 115, 95, 39, 129, 0, 2, 60, 60, 5936, 0, 2, 17645, 17693, 5, '', 410, 1, 1693521509, 2979069834, 1, 0, 0, 1693521510, 0, 0, 1, 1, 1, 1, 1, 0, 0, 1, 0, 0, 43200, -1, 2520, 10, 0, 12, 155, 12, 155, 12, 155, 12, 93, 10, 0, 10, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, -1, 0, 0, 0, 0, 0, 0, 0, 0, 0, 1, 0, 0, 0, 100, 0, 0, 0, 0, '', 0),
(2, 'Sorcerer Sample', 1, 1, 8, 1, 185, 185, 4200, 113, 115, 95, 39, 129, 0, 0, 90, 90, 0, 0, 2, 17646, 17693, 5, '', 470, 1, 1693525605, 2979069834, 1, 0, 0, 1693525606, 0, 0, 1, 1, 1, 1, 1, 0, 0, 2246, 0, 0, 43200, -1, 2520, 10, 0, 10, 0, 10, 0, 10, 0, 10, 0, 10, 0, 10, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, -1, 0, 0, 0, 0, 0, 0, 0, 0, 0, 1, 0, 0, 0, 100, 0, 0, 0, 0, '', 0),
(3, 'Druid Sample', 1, 1, 8, 2, 185, 185, 4200, 113, 115, 95, 39, 129, 0, 0, 90, 90, 0, 0, 2, 17645, 17692, 5, '', 470, 1, 1693525619, 2979069834, 1, 0, 0, 1693525622, 0, 0, 1, 1, 1, 1, 1, 0, 0, 1693521967, 0, 0, 43200, -1, 2520, 10, 0, 10, 0, 10, 0, 10, 0, 10, 0, 10, 0, 10, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, -1, 0, 0, 0, 0, 0, 0, 0, 0, 0, 1, 0, 0, 0, 100, 0, 0, 0, 0, '', 0),
(4, 'Paladin Sample', 1, 1, 8, 3, 185, 185, 4200, 113, 115, 95, 39, 129, 0, 0, 90, 90, 0, 0, 2, 17646, 17693, 5, '', 470, 1, 1693525608, 2979069834, 1, 0, 0, 1693525609, 0, 0, 1, 1, 1, 1, 1, 0, 0, 1693521682, 0, 0, 43200, -1, 2520, 10, 0, 10, 0, 10, 0, 10, 0, 10, 0, 10, 0, 10, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, -1, 0, 0, 0, 0, 0, 0, 0, 0, 0, 1, 0, 0, 0, 100, 0, 0, 0, 0, '', 0),
(5, 'Knight Sample', 1, 1, 8, 4, 185, 185, 4200, 113, 115, 95, 39, 129, 0, 0, 90, 90, 0, 0, 2, 17644, 17694, 5, '', 470, 1, 1693525614, 2979069834, 1, 0, 0, 1693525615, 0, 0, 1, 1, 1, 1, 1, 0, 0, 1693521624, 0, 0, 43200, -1, 2520, 10, 0, 10, 0, 10, 0, 10, 0, 10, 0, 10, 0, 10, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, -1, 0, 0, 0, 0, 0, 0, 0, 0, 0, 1, 0, 0, 0, 100, 0, 0, 0, 0, '', 0);
COMMIT;



INSERT INTO `player_items` (`player_id`, `pid`, `sid`, `itemtype`, `count`, `attributes`) VALUES
(1, 11, 101, 23396, 1, ''),
(2, 1, 101, 7992, 1, ''),
(2, 3, 102, 2854, 1, 0x24012600000080),
(2, 4, 103, 7991, 1, ''),
(2, 5, 104, 3059, 1, ''),
(2, 6, 105, 3074, 1, ''),
(2, 7, 106, 3559, 1, ''),
(2, 8, 107, 3552, 1, ''),
(2, 10, 108, 2920, 1, ''),
(2, 11, 109, 23396, 1, ''),
(2, 102, 110, 266, 20, 0x0f14),
(2, 102, 111, 268, 20, 0x0f14),
(3, 1, 101, 7992, 1, ''),
(3, 3, 102, 2854, 1, 0x24012600000080),
(3, 4, 103, 7991, 1, ''),
(3, 5, 104, 3059, 1, ''),
(3, 6, 105, 3066, 1, ''),
(3, 7, 106, 3559, 1, ''),
(3, 8, 107, 3552, 1, ''),
(3, 10, 108, 2920, 1, ''),
(3, 11, 109, 23396, 1, ''),
(3, 102, 110, 266, 20, 0x0f14),
(3, 102, 111, 268, 20, 0x0f14),
(4, 1, 101, 3355, 1, ''),
(4, 3, 102, 2854, 1, 0x24012600000080),
(4, 4, 103, 3571, 1, ''),
(4, 5, 104, 35562, 1, ''),
(4, 6, 105, 3350, 1, ''),
(4, 7, 106, 8095, 1, ''),
(4, 8, 107, 3552, 1, ''),
(4, 10, 108, 2920, 1, ''),
(4, 11, 109, 23396, 1, ''),
(4, 102, 110, 266, 20, 0x0f14),
(4, 102, 111, 268, 20, 0x0f14),
(4, 102, 112, 3447, 100, 0x0f64),
(4, 102, 113, 3277, 1, 0x0f01),
(5, 1, 101, 3375, 1, ''),
(5, 3, 102, 2854, 1, 0x24012600000080),
(5, 4, 103, 3359, 1, ''),
(5, 5, 104, 3409, 1, ''),
(5, 6, 105, 7774, 1, ''),
(5, 7, 106, 3372, 1, ''),
(5, 8, 107, 3552, 1, ''),
(5, 10, 108, 2920, 1, ''),
(5, 11, 109, 23396, 1, ''),
(5, 102, 110, 268, 10, 0x0f0a),
(5, 102, 111, 266, 10, 0x0f0a),
(5, 102, 114, 7773, 1, ''),
(5, 102, 115, 17824, 1, '');
COMMIT;