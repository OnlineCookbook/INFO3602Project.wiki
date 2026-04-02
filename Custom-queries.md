Custom Query 1: Featured Recipes
This query retrieves recipes that have been marked as "featured" in order to highlight selected content on the homepage.

Implementation:
The query uses a meta_query to filter recipes based on a custom field (featured) with a value of 1.

Explanation:
By using a custom field, the system allows administrators to control which recipes are featured without modifying the code. This supports dynamic content curation.

Custom Query 2: Trending Recipes
This query displays recipes that are considered “trending” based on popularity.

Implementation:
The query orders recipes using a custom meta field (rating) in descending order.

Explanation:
Sorting by a numeric meta value ensures that the most popular recipes appear first, providing users with relevant and engaging content.

Custom Query 3: Filtered Recipe Archive
This query allows recipes to be filtered based on specific categories or criteria, improving content organization and user navigation.

Implementation:
The query uses a tax_query to retrieve recipes belonging to a selected category (e.g., desserts).

Explanation:
This enables users to browse recipes based on their preferences, making the system more flexible and user-friendly.
