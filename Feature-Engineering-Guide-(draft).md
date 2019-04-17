## Email address

The specific context here is to engineer features to help with fraud - and credit risk scoring, but these features may well generalize to other use cases. You may be surprised at how many features we can engineer from a single email address.

- **email_host_is_throwaway** A boolean feature to check if email provider is a temporary email address. Some people may use a so-called throwaway email host. The intuition is that people who use a disposable email address are less trustworthy than people who use a more common - or personal - email provider. We want our model to see the difference between `johndoe@johndoeconstruction.com` and `johndoe@mailinator.com`. To create this feature we may use a [freely available list of disposable emails](https://github.com/wesbos/burner-email-providers/blob/master/emails.txt), add it to a set, and check set membership. The list may be updated, without retraining the model, though retraining the model may help improve performance.

- **email_name_readability_score** A float value to encode how likely the email name is a real name. The intuition is that people who are serious about their email address use a real name, making them more trustworthy. We want the model to see the difference between `maria.gonzalez@gmail.com`, `beermaster@gmail.com`, and `xhsdaffbpaxu@gmail.com`. For creating this feature we fit a 2-char Markov model on a corpus of names. This Markov model encodes the probability that one char follows another char. Taking the average gives us a readability score, which assigns increasingly lower probability to email names that are unlikely to be real names. An added benefit of this encoding is that similar names get a similar encoding. For instance: `student1403931@school.edu` will have a value very close to `student1403942@school.edu`, allowing the model to see that these email addresses are very similar.

- **email_nr_seen_before** An int feature encoding how many times the email was seen before by the company. The intuition here is that emails with a history with the company are less likely to be fraudsters.

- **external_data_provider_email_age** An int feature encoding the days since the email address was first seen. There are external data providers that offers the age of the email address. Perhaps they've bought up large amounts of mailing - or spam lists and can calculate when the address was first added or when an email was first delivered to the address. The intuition is that email addresses which have a longer history are more trustworthy: fraudsters use relatively new email addresses, as they have to change email addresses for every new attempt. Our model needs to know if the email address was around for years vs. just a few days.

- **external_data_provider_email_is_leaked** A boolean feature to encode if the email address was leaked/hacked. Fraudsters may notice that they are getting blocked when creating brand new email addresses, so then they resort to using old hacked addresses found in email dumps. The intuition is that using a hacked email address is indicative of fishy behavior. With this feature the model may be able to spot this.

- **external_data_provider_email_is_industry_blacklist** A boolean feature encoding if the email is part of an industry blacklist. Companies increasingly collaborate to combat fraudsters industry-wide. Fraudsters rarely target a single company, but use a scattershot approach. If company A gets defrauded and takes a loss, they may add the email to a blacklist, so company B does not suffer the same faith.

- **email_name_legal_name_distance** A float value encoding the distance between the email name and the legal name. If the legal name is available to you as another feature (for instance, via a credit check provider, or delivery address) you could calculate the string distance between the email name and the legal name. The intuition is that using an email name close to your legal name makes the email address more trustworthy. Fraudsters may not care to perfectly match this. String distance could be calculated with Levenshtein distance or difflib. Now the model can spot the fishy `john.doe@gmail.com` for an account with the legal name `Maria Gonzalez`.

- **email_name_legal_name_first_char_match** A boolean feature encoding a more simplistic form of name similarity. For instance, the legal name may contain many more family names, so that the distance score above suffers. We want the model to know that even though `mariag@gmail.com` and `Maria De Sauza Gonzalez` have a large distance, that they are still relatively similar.

- **email_name_nr_characters** An int encoding the length of the email name. The intuition here is that extremely long or extremely short (`w@ww.com`) email names are anomalous. We've encountered email names of over 256 characters.

- **email_name_nr_numbers** An int feature encoding the number of numbers in the email address. Fraudsters are more likely to use numbers in their email - or username. This could be a proxy for the age of the email (the older email address have taken the email names without the numbers) or a rather simplistic method to keep count of their email addresses to use for fraud (yes, we've seen `john.doe1003@`, `john.doe1004@`, `john.doe1005@`, ...).

- **email_name_nr_non_alpha** An int feature encoding number of non-alpha characters. There are quite a lot of [non-alpha characters allowed](https://en.wikipedia.org/wiki/Email_address#Local-part) in the local email name part of an email address. This feature captures them all.

- **email_name_alpha_relative** A float value encoding the relative number of non-alpha characters (`1`, `_`, `.`) relative to the number of alpha characters. The intuition here is that `maria.gonzalez1982@gmail.com` looks more trustworthy than `k84413@gmail.com`. Can be created by dividing the number of alpha characters (or total characters) by the number of non-alpha characters.

- **email_name_has_plus** A boolean feature encoding if the email uses a plus (`+`) sign. Some email providers allow you to add a plus sign. There is legit usage for this (one can track if the service sends you spam) and in that case the presence of a plus sign can be a proxy for technical aptitude (not everyone knows of this trick). A more nefarious use may be to create a unique email address to create multiple accounts. We want the model to see the difference between `maria.gonzalez@gmail.com` vs. `john.doe+spam12@gmail.com`.

- **email_name_nr_dots** An int feature for the number of dots in the email name. Similar to the plus sign trick, some email providers ignore the dots in the email, so mail to `john.doe@gmail.com` is delivered to `johndoe@gmail.com`.

- **email_name_nr_underscores** An int feature for the number of underscores in the email name. The intuition: More underscores is less trustworthy.

- **email_tld_is_gov** / **email_tld_is_edu** A boolean feature to denote an email address from a government or edu organization. The intuition is that .edu and .gov domains are more trustworthy than non-.edu / non-.gov domains.

- **email_host_is_subdomain** A boolean feature that checks if the email address is on a subdomain.

- **email_is_self_inviter** A float feature encoding similarity between email name and the email name of an inviter. This is a very specific feature for the case where users may invite other users. Some people will abuse that to invite accounts they created themselves.

- **email_host_popularity** A Label Count encoded feature of the email host. This treats very popular email hosts (`gmail`, `hotmail`) or very uncommon email hosts (`johndoeconstruction`, `mariaflowershop`) as similar. The intuition is that fraudsters may flock to a certain email host.

- **email_tld_popularity** A Label Count encoded feature of the email tld. This shows the model the difference between a common TLD (`.com`) and an uncommon TLD (`.info`). In interaction with other features, it also encodes the fact that `@gmail.com` is different from `@gmail.biz`.

- **email_tld_nr_chars** An int feature denoting length of the email address. In more recent years the amount of TLD's has grown. There are now TLD's such as `.marketing` or `.amazon`. We want our model to treat these longer TLD's as similar, and distinguish them from TLD's such as `.ai` or `.io`.